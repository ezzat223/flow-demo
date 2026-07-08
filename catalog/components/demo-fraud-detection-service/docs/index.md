# Demo: Fraud Detection Service

## What this is

This is a **demo** component representing an AI model-serving service for
real-time fraud detection. It's part of the `demo-fraud-detection-system`
and is used to demonstrate how our AI-only generator output would look and
feel once registered in Backstage.

## Responsibilities

- Load and serve the trained fraud-detection model
- Expose a scoring endpoint via `demo-model-inference-api`
- Emit inference metrics for monitoring

## Architecture

```
[demo-model-inference-dashboard] --consumes--> [demo-model-inference-api]
                                                        |
                                                provides |
                                                        v
                                        [demo-fraud-detection-service]
                                                        |
                                              backed by |
                                                        v
                                       [demo-fraud-detection-infra]
```

## Related

- **System:** `demo-fraud-detection-system`
- **API:** `demo-model-inference-api`
- **Infra resource:** `demo-fraud-detection-infra`
- See [ADR 0001](adr/0001-model-serving-framework.md) for the model-serving
  framework decision behind this service.

## Search demo note

This page intentionally mentions **"fraud"** and **"model serving"**
several times so that searching for either term in Backstage's search
plugin surfaces this page once the repo is imported.
