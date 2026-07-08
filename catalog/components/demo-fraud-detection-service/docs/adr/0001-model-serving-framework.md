# ADR 0001: Model Serving Framework for Fraud Detection

**Status:** Accepted

## Context

Today, ADRs across the org live inconsistently — some in a repo's root
`/docs`, some in wikis, some not written down at all. This makes it hard for
new engineers joining an AI-only project (like a real fraud-detection
service) to find out *why* a given serving framework, model format, or
deployment pattern was chosen.

This demo ADR shows what a **centralized, discoverable ADR** looks like once
TechDocs is wired up: it lives next to the code, renders in Backstage, and
is searchable alongside every other component's documentation.

## Decision

For this demo, the fraud-detection service standardizes on serving the
model behind a single scoring endpoint (`demo-model-inference-api`), with
the model artifact and serving code versioned together in the component
repo, rather than split across a separate "model repo" and "serving repo."

## Consequences

- **Positive:** one component, one lifecycle, one set of docs and owners —
  easy to find in the catalog.
- **Positive:** the API entity cleanly captures the contract between this
  service and any consumer (e.g. `demo-model-inference-dashboard`).
- **Trade-off:** larger repos for teams that iterate on models much faster
  than serving code; a real adoption of this pattern should revisit this
  ADR if that becomes a bottleneck.

## Mapped to our initiative

This ADR itself is the demonstration: once this repo is imported, guild
members can see exactly how our currently ad hoc ADR practice would look if
consolidated into Backstage TechDocs.
