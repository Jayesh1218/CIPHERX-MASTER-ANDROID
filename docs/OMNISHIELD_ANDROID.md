# CIPHERX OMNISHIELD Android client

The Android app is the sole operator-facing client. It remains Jetpack Compose and connects to the separate FastAPI backend over HTTPS using the existing encrypted Android Keystore credential vault.

## OMNISHIELD screen

The OMNISHIELD screen now connects to:
- `GET /v1/omni/status` for service counters and execution mode.
- `GET/POST /v1/omni/assets` to view and register assets the operator owns or is authorized to administer.
- `GET/POST /v1/omni/tasks` to create governed task plans and review the queue.

Task types supported by the current backend are `asset_inventory`, `security_review`, `fraud_triage`, `device_posture`, `incident_response`, `app_build_plan` and `compliance_review`. Security review requires an approved engagement and an asset registered to that same engagement. Device posture, fraud triage and incident response require a registered asset/evidence source.

The screen does not remotely inspect arbitrary devices or run commands. Current API tasks are planning-only and remain in `queued_review`. The UI must not describe this as live scanning or autonomous containment.

## Current Android security posture

- HTTPS-only API client.
- Backend token stored encrypted using Android Keystore AES-GCM.
- Backup disabled for the application.
- No provider API keys embedded in the APK.
- No broad device-monitoring permissions are requested.

## Required next client milestones

1. Add first-class login/session management and MFA rather than a shared bearer token.
2. Add a structured asset list/detail view and signed device enrollment.
3. Add explicit engagement selection to the asset/task workflows.
4. Add approval inbox with a clear action/asset/scope/expiry summary.
5. Add live connector status only after an authenticated endpoint connector is implemented.
6. Add physical-device accessibility, network-failure, token-expiry and end-to-end tests.
