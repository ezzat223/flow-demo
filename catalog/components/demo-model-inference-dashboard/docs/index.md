# Demo: Model Inference Dashboard

## What this is

This is a **demo** software-only component: a lightweight web dashboard
that lets fraud analysts review live scores coming out of the
`demo-fraud-detection-service` model, via `demo-model-inference-api`.

## Responsibilities

- Poll / subscribe to inference results from the fraud-detection API
- Render score distributions and flagged-transaction lists
- Provide drill-down into individual scored transactions

## Related

- **System:** `demo-fraud-detection-system`
- **API consumed:** `demo-model-inference-api`
- **Provided by:** `demo-fraud-detection-service`

## Search demo note

This page mentions **"Terraform"** is *not* part of this component's
concerns on purpose — search for "Terraform" during the demo and this page
should **not** be a top hit, while `demo-fraud-detection-infra` should be.
