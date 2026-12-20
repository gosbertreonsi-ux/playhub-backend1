# PlayHub Backend

## Architecture and request flow

```mermaid
flowchart LR
N0["Client"] --> N1["Express gateway"] --> N2["Video or payment route"] --> N3["Provider integration"]
```

## Actual selected folder structure

```text
playhub-backend1/
server.js
.env.example
.gitignore
docs/cloudflare-migration-readiness.md
package.json
package-lock.json
README.md
```

Paths are from inspected repository listings; braces group actual siblings. Unexpanded directories and ancillary configuration are omitted.

## Local installation

Use a maintained Node.js version compatible with the manifest. Run npm.cmd ci. Review .env.example and configure authorized sandbox credentials, then npm.cmd start.

## Engineering review

GET /api/health, /api/videos, /api/verify-video, /api/check-payment-status, /api/payments/status/:id; POST /api/videos, /api/initialize-payment, /api/payments/initiate; DELETE /api/videos/:id. Video mutations use requireAdmin. Review payment verification, idempotency, provider credentials and CORS; do not process real payments during smoke tests.

## Verification and release

Verify health and route authorization using sandbox data. Capture genuine screenshots after running. No verified public URL. Source review only: no runtime tests, screenshots or application repairs performed.
