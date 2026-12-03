---
title: How VORQ works
description: The components of the VORQ network, the life of a job, and sync calls to a provider's own endpoint.
---

VORQ is an inference exchange with two ways to buy. **Jobs** are async: clients submit them, independent providers claim and run them, and each settles on-chain. A job is submit-and-poll: you get a job id in milliseconds and read the result when it is ready. **Sync calls** are streamed Chat Completions calls straight to a provider's own OpenAI-compatible endpoint, billed against the same prepaid balance and settled on-chain within about 14 hours ([Sync calls](#sync-calls)).

## Components

```
Client SDK (Python / JS)          Provider daemon (vorqd)
        │                            │                 │
        │ HTTP                       │ HTTP            │ HTTP
        ▼                            ▼                 ▼
┌────────────────────────────────────────┐   ┌──────────────────────────┐
│  Coordinator                           │   │ Provider's inference API │
│  /v1/*  client API                     │   │ (vLLM, OpenAI-compatible,│
│  /evm/* provider API                   │   │  queue-style)            │
└───────────────────┬────────────────────┘   └──────────────────────────┘
                    │ reads state, relays signed operations
                    ▼
┌────────────────────────────────────────┐
│  Contracts on Base                     │
│  JobRegistry · ProviderRegistry ·      │
│  AskRegistry                           │
└────────────────────────────────────────┘
```

| Component | Role |
|---|---|
| [Python SDK](/docs/python) / [JavaScript SDK](/docs/js) | Submit jobs and batches, read results through `/v1/*`; find a provider's sync endpoint and call it with the stock `openai` client. |
| [Provider daemon](/docs/provider) | Publishes asks, claims jobs, runs them on your backend, settles. Optionally serves its own sync endpoint. |
| [Coordinator](/docs/coordinator) | Serves the API, indexes the chain, relays signed operations and pays their gas. Keeps the ledger of sync calls and settles it on-chain. |
| [Contracts](/docs/contracts) | The settlement authority: job state, provider registry, ask book. |

Neither SDK holds an RPC client or sends raw transactions. Each signs its own EIP-712 payloads; the coordinator relays them. The contracts verify every signature, so relaying confers no authority.

## Payment

The chain is **Base**, and everything is paid in **USDC** from a **prepaid balance** the `JobRegistry` contract holds for your wallet. You fund it with a signed EIP-3009 deposit authorization, which the coordinator relays — there is no approval transaction and no ETH needed — or with an [x402 top-up](#top-up-with-x402). A job locks its worst-case cost from the balance when a provider claims it and returns what it did not use at settlement.

`GET /v1/balance` reports `balance` (on-chain), `reserved` (what open orders and unsettled sync calls hold) and `available`, the figure you can spend. A withdrawal takes the whole balance: your wallet sends `requestWithdraw()` itself (the one transaction it pays a little ETH for), and 24 hours later the whole remaining balance is paid out to it. There is no partial or instant withdrawal. See [Balance](/docs/coordinator/reference/client-api#balance).

## Life of a job

| Protocol state | Client status | Meaning |
|---|---|---|
| Open | `queued` | Posted, waiting for a provider. |
| Claimed | `in_progress` | A provider is running it. |
| Settled | `completed` | Result delivered and paid. |
| Cancelled — `cancelled` | `cancelled` | The client cancelled it. |
| Cancelled — `expired` | `cancelled` | No provider claimed it in time. |
| Cancelled — `provider_fail` | `failed` | The provider reported failure. |
| Cancelled — `reclaim` | `failed` | Claimed but not settled within the window. |

A job ends for exactly one reason: `settled`, `cancelled`, `expired`, `provider_fail` or `reclaim`. You are charged for compute only on settled jobs.

## Completion window (`sla`)

`sla` is the maximum time a job may take; jobs usually finish sooner.

| Window | SDK alias | Typical use |
|---|---|---|
| `"1h"` | `async` | Interactive-ish work: minutes, up to an hour. |
| `"24h"` | `batch` | Bulk work: minutes to several hours, 24 hours at most. |

The SDKs also accept `sync`, which names the sync tier below. It is not a job window: submitting a job with it is refused before anything is sent.

## Models

Model ids are `family:quantization`, for example `deepseek-v4-pro:fp8`. Each variant has its own order book and prices. A bare family name resolves to the highest-precision registered variant. `GET /v1/models` lists what the network serves.

## OpenAI compatibility

- The Batch API is endpoint-compatible.
- Single text requests work through the Responses API — in background mode, or synchronously with the connection held until the job settles.
- Text payloads are standard OpenAI request and response objects, so the stock `openai` client works against VORQ.
- Chat Completions, streamed or not, works at a provider's sync endpoint, with the stock `openai` client and the SDK's sync transport, which signs each call ([Sync calls](#sync-calls)).

The coordinator has no live `/v1/chat/completions`; that route is served only by providers' sync endpoints. Media-output models use `/v1/jobs`, which the SDKs expose as one surface for every modality.

## Sync calls

A provider can serve its chat models on its own endpoint, `https://<name>.provider.vorq.co/v1`. You call it directly, the answer streams back at once, and there is no job, no order and no transaction per call. The coordinator lists each provider's endpoint and sync rates, and the SDKs pick the cheapest for a model.

**How a call is paid.**

1. Your client pays with the standard x402 `PAYMENT-SIGNATURE` header, under the scheme `vorq-balance`; there is no API key and no account. It carries a typed signature naming the provider, the call's ceiling at its sync rates plus the fee, a fresh nonce, and an expiry. It means "debit my balance for this call", and it is accepted once. **With a wallet key** (both SDKs), your wallet signs every call, with an expiry 72 hours out. **With a browser wallet** (the JS SDK), you approve one session in your wallet: it names a throwaway key the page keeps in local storage, which then signs each call until the session ends, at most 72 hours later; the SDK asks again when about half of it is left. A request without the header, or with one that is refused, is answered `402` with the exact requirement in the `PAYMENT-REQUIRED` header, so any client that speaks x402 can build the payment from it. Smart-contract wallets cannot make sync calls; they can still top up, run jobs and withdraw.
2. Before it starts, the provider has the coordinator **lock** the call's ceiling (its input size and output cap at the provider's sync rates, plus the protocol fee, 1% today). A call draws on your whole `available` balance, and a lock above its signed ceiling is refused. If the balance is short, the answer is `402` naming your [top-up URL](#top-up-with-x402). Nothing is sent on-chain, not even for your first call.
3. When the call ends, the provider reports the backend's token usage. The coordinator **charges** it at the same rates, keeps `charge + fee` reserved and releases the rest of the lock at once. A disconnect mid-stream is still billed for what was generated; a call that fails with no usage is charged nothing.
4. Every 3 hours the coordinator posts the new charges on-chain as a batch, and 12 hours later settles it: your balance is debited the total, and each provider is credited its share. Your sync usage is debited, and providers are credited, within about 14 hours of a call.

So `available` drops the moment a call is charged, while your on-chain `balance` moves only when the batch settles. It is one balance: jobs and sync calls spend from the same funds. `GET /v1/sync/calls` lists every lock and charge of your wallet; it is the only record of what each call cost.

**What it trusts.** The coordinator decides every lock and charge, and the contract does not check individual calls: batches are sent by one settlement key. Every debit in a batch must carry your wallet's own signature, or a session key's together with your approval of that key, less than 72 hours old; the contract refuses anything else. So money of a wallet that made no sync call in the last 72 hours is out of the key's reach. A signature posted in a batch can be reused by that key until it expires, and a batch posted while a signature was valid can still settle after it expires, unless the key is replaced first. Whatever a batch takes goes only to registered providers and the protocol treasury, and only 12 hours after the batch is posted, which is the time to replace the key if a batch looks wrong. Replacing it cancels every batch not yet settled; the real charges are posted again and wait the 12 hours afresh. A signed payment pays for one call at one provider, up to its ceiling. A browser session key can sign calls for your wallet until the session ends, so treat the page's storage like a short-lived key. Requests are not encrypted to the provider: it sees what you send, as with any hosted API. The coordinator must be reachable for a call to start.

**Leaving.** The 24-hour exit is what keeps a lock binding: once you request a withdrawal, new sync calls are refused, calls already running finish and are charged, and those charges settle before the payout.

### Top up with x402

`POST /v1/deposits/x402/{owner}?amount=<USD>` takes a standard x402 `exact` payment in USDC on Base and credits it to that wallet's balance, less the flat deposit fee; nothing else changes. A stock x402 client handles the exchange: the first request answers `402` with the offer, the client signs a USDC transfer authorization, and the retry is settled and credited. The payment goes to an address the `JobRegistry` derives for your wallet, so nobody holds your funds on the way; USDC sent to that address directly is credited by anyone calling `sweep`. The credited balance pays for jobs and, from a key or browser wallet, sync calls. The hosted coordinator's minimum is 5 USD (`amount=5`), and stock x402 clients refuse any single payment over 1 USD unless you raise their cap. No sign-in is needed, so anyone can top up any wallet.

**Go further:**

- Call a sync endpoint: [JavaScript](/docs/js/guides/use-the-openai-package#stream-from-a-sync-endpoint) · [Python](/docs/python/guides/use-the-openai-client#stream-from-a-sync-endpoint)
- Serve one as a provider: [Serve sync calls](/docs/provider/guides/serve-sync-calls)
- The coordinator's doors: [top-up](/docs/coordinator/reference/client-api#post-v1depositsx402owner), [sync calls](/docs/coordinator/reference/client-api#get-v1synccalls), [holds and settlement](/docs/coordinator/reference/provider-api#sync-holds)
- On-chain: [deposit address and sweep](/docs/contracts/concepts/escrow-and-fees#deposit-address-and-sweep), [sync settlement](/docs/contracts/concepts/escrow-and-fees#sync-settlement)

## Privacy

Job payloads are encrypted. An order addressed to a specific provider is sealed to that provider's registered key, so only it can open the payload. An open order is sealed to the coordinator's escrow key, which releases the payload key only to the provider whose claim the chain accepted. Sync calls are not sealed: the provider serving one sees the request.
