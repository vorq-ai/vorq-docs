---
title: Verify the TEE endpoint
description: Check that the VORQ provider's sync endpoint runs in an Intel TDX VM, and which Docker images run there.
---

The VORQ provider's [sync endpoint](./how-it-works.md#sync-calls), `https://vorq.provider.vorq.co`, runs in a trusted execution environment (TEE): a genuine Intel TDX VM, started by [dstack](https://github.com/Dstack-TEE/dstack) from a published compose file whose images are pinned by digest. TLS ends inside that VM. The steps below let you check this yourself.

## What this does not prove

- **The encrypted settings.** The compose file shows the names of the VM's secret variables, not their values. Which model host the endpoint calls is one of those values.
- **The model host.** The endpoint forwards each prompt to the host that runs the model. That host either runs in a TEE too or has a zero-retention policy, as the [privacy policy](https://vorq.co/privacy) says. This check covers the endpoint only.
- **The build.** You learn exactly which image runs, not that it was built from our public source code.
- **This very moment.** The evidence is made when the certificate is issued or the VM starts. It is not a fresh challenge for each connection.

Other providers' endpoints are not covered.

## Check it

You need `curl`, `jq`, `openssl`, `shasum` and Docker. Run every step in the same empty folder.

### 1. Download the evidence

```sh
curl -fsSO "https://vorq.provider.vorq.co/evidences/{attestation.json,sha256sum.txt,acme-account.json,cert-vorq.provider.vorq.co.pem}"
```

### 2. Verify the Intel TDX quote

Start dstack's open-source [verifier](https://github.com/Dstack-TEE/dstack/tree/master/dstack/verifier) on your machine and send it the attestation. It needs internet access: it downloads Intel's certificates and may download the VM's OS image.

```sh
docker run -d --rm --name dstack-verifier --platform linux/amd64 \
  -p 127.0.0.1:18080:8080 ghcr.io/dstack-tee/dstack-verifier:0.6.8

until curl -fs http://127.0.0.1:18080/health; do sleep 1; done

curl -sS -d @attestation.json http://127.0.0.1:18080/verify > result.json
docker stop dstack-verifier

jq '{is_valid, reason, tcb_status: .details.tcb_status}' result.json
```

Expect:

```json
{
  "is_valid": true,
  "reason": null,
  "tcb_status": "UpToDate"
}
```

`is_valid` covers Intel's signature, the VM's event log and its OS image. It does not depend on `tcb_status`, so check both: `UpToDate` means the machine has Intel's current security updates.

### 3. Tie the quote to the files

The quote carries the SHA-256 of `sha256sum.txt`, which in turn lists the certificate.

```sh
jq -r '.details.report_data[0:64]' result.json
shasum -a 256 sha256sum.txt | cut -c1-64
shasum -a 256 -c sha256sum.txt
```

Expect the first two lines to be identical, then:

```
acme-account.json: OK
cert-vorq.provider.vorq.co.pem: OK
```

### 4. Tie the files to your connection

Compare the certificate the endpoint serves you with the one in the evidence.

```sh
openssl s_client -connect vorq.provider.vorq.co:443 -servername vorq.provider.vorq.co </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256
openssl x509 -in cert-vorq.provider.vorq.co.pem -noout -fingerprint -sha256
```

Expect two identical fingerprints. If they differ, the certificate may have been renewed since you downloaded the evidence: start again from step 1.

### 5. Read what runs in the VM

The quote also covers the SHA-256 of the VM's compose file.

```sh
curl -fsSO https://vorq.provider.vorq.co/evidences/app-compose.json

jq -r .details.app_info.compose_hash result.json
shasum -a 256 app-compose.json | cut -c1-64
```

Expect two identical lines. The file is then the one the VM started from, and you can read its images:

```sh
jq -r .docker_compose_file app-compose.json | grep image:
```

Expect every image to end in `@sha256:` and a digest. Drop the `grep` to read the whole compose file.
