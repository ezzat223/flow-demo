# demo-backstage-capabilities

A **content-only** repo — catalog entities, TechDocs, and Software
Templates — for demonstrating Backstage capabilities to the Software
Guild, in the context of our **"Reusable Components Library & Process"**
inner-source initiative.

This repo is **not** a Backstage application. It contains no
`create-app` output, no `packages/app`, no `packages/backend`. It is meant
to be pushed to GitHub and then **imported remotely** into our existing,
already-running Backstage instance (Postgres-backed, separate repo),
exactly the way a real team's repo would be onboarded via inner-source.

Every entity in this repo is prefixed `demo-` so it's obviously
distinguishable from real catalog entries once imported into the shared
instance.

---

## What's in here, and why

```
catalog/
  org/            Group + User entities (demo-flow-pillar and two sub-teams)
  systems/        The System that groups the related demo components
  components/     One AI-serving Component, one software-only Component
                  (each with its own docs/ + mkdocs.yml for TechDocs)
  resources/      A Resource representing Terraform-managed infra
  apis/           An API entity with a provided-by / consumed-by relationship
templates/
  ai-only/            Mirrors our real "AI-only" generator
  software-only/      Mirrors our real "Software-only" generator
  ai-and-software/    Mirrors our real "AI+Software" generator
all.yaml          Root Location — the ONE file to register to pull in everything
```

Rationale for the structure: Backstage discovers catalog entities and
templates via `Location` entities that point at YAML files (by URL, since
this is a remote repo relative to the running instance). Keeping one
`catalog-info.yaml` (or `template.yaml`) per component/template, plus a
single root `all.yaml` index that lists every target, means registration
against the live instance is **one paste**, while the underlying files
stay organized the way a real onboarded repo would be.

---

## Registration steps (run these against the existing Backstage instance)

First, push this repo to GitHub (e.g. `github.com/demo-org/demo-backstage-capabilities`,
adjust to your actual org/repo name), then note the **raw URL** of `all.yaml`, e.g.:

```
https://raw.githubusercontent.com/demo-org/demo-backstage-capabilities/main/all.yaml
```

### a. UI method (fastest — no redeploy needed)

1. In the running Backstage instance, go to **Create → Register Existing Component**
   (or the "Register Existing Component" button on the Catalog page).
2. Paste the raw GitHub URL of `all.yaml` from above.
3. Click **Analyze**, then **Import**. All entities and templates listed in
   `all.yaml`'s `targets` are pulled in immediately.

### b. Config method (persists across restarts / GitOps-friendly)

Add this to the **Backstage repo's** `app-config.yaml` (or
`app-config.production.yaml`), under the existing `catalog` key:

```yaml
catalog:
  locations:
    - type: url
      target: https://raw.githubusercontent.com/demo-org/demo-backstage-capabilities/main/all.yaml
```

Redeploy/restart the Backstage backend for this to take effect. Because
`all.yaml` is a `Location` entity whose `targets` are relative paths, you
only ever need this **one entry** here — new entities/templates added
inside this content repo later just need to be added to `all.yaml`'s
`targets` list, not to `app-config.yaml` again.

> **Assumption to confirm:** the `catalog:register` and `publish:github`
> Scaffolder actions used by the templates in this repo assume the running
> instance already has a working GitHub integration (token/App) configured
> for the `github.com` host, since that's typically already true for a
> live instance but wasn't something this repo can verify without access
> to it. If template runs fail at the "Publish" step, check
> `integrations.github` in the Backstage repo's `app-config.yaml`.

---

## Demo script (10–15 minutes, click order)

1. **Catalog overview** *(2 min)* — Open **Catalog**, filter by tag `demo`.
   Point out the mix of kinds: `demo-fraud-detection-service` (Component,
   type `service`), `demo-model-inference-dashboard` (Component, type
   `website`), `demo-fraud-detection-infra` (Resource), and
   `demo-model-inference-api` (API) — all grouped under the
   `demo-fraud-detection-system` System.

2. **Ownership / org structure** *(2 min)* — Open the `demo-flow-pillar`
   Group. Show its two child teams (`demo-fraud-platform-team`,
   `demo-ml-platform-team`) and members (`demo-jane-doe`,
   `demo-john-smith`, `demo-amy-lee`). Click into
   `demo-fraud-detection-service` and show its **Owner** links back to
   `demo-fraud-platform-team`.

3. **System diagram** *(1 min)* — Open `demo-fraud-detection-system` and
   show the auto-generated relationship diagram: Component → System →
   Resource/API.

4. **API relationships** *(2 min)* — Open `demo-model-inference-api`.
   Show **Provided APIs** (from `demo-fraud-detection-service`) and
   **Consumed APIs** (from `demo-model-inference-dashboard`) — this is the
   "provided by / consumed by" relationship view.

5. **TechDocs** *(2 min)* — From `demo-fraud-detection-service`, click the
   **Docs** tab. Show the rendered `index.md`, then drill into
   **ADR 0001: Model Serving Framework** — call out that this is exactly
   what centralizing our currently-inconsistent ADR practice would look
   like.

6. **Search** *(1 min)* — Use the global search bar for **"fraud"** and
   then **"Terraform"**. Show that `demo-fraud-detection-infra` and the
   fraud-detection docs surface, while unrelated demo content doesn't —
   no extra config was needed, just real descriptions in the content.

7. **Software Templates** *(3–4 min)* — Go to **Create**, filter by tag
   `demo`. Run **Demo: AI-only Project** (or whichever fits the room) with
   a throwaway name, showing the form (project name, owner, description),
   then the resulting scaffolded repo + auto-registered `catalog-info.yaml`
   appearing back in the Catalog. Mention the other two templates
   (`software-only`, `ai-and-software`) mirror our other two generator
   types the same way.

8. **Wrap-up / gap-mapping** *(1 min)* — Use the table below to connect
   what was just shown back to the initiative's goals.

---

## Mapped to our initiative

| Backstage capability demoed | Gap it solves in "Reusable Components Library & Process" |
|---|---|
| Software Catalog (`catalog/`) | Central discoverability — today, knowing what exists (AI-only vs Software-only vs AI+Software projects, shared infra) requires tribal knowledge; the catalog makes it browsable and filterable. |
| TechDocs + ADR page | Consolidates our currently inconsistent ADR practice (some repos, some wikis, some nowhere) into one place, versioned with the code, rendered automatically. |
| Software Templates (`templates/`) | Gives our existing template repo generator a self-service front end with governed inputs (owner, description) and automatic catalog registration — an upgrade path, not a replacement. |
| System / API entities + relationships | Makes implicit dependencies (which dashboard talks to which model-serving API, which infra backs which service) explicit and visualized, instead of living only in engineers' heads. |
| Ownership (`Group`/`User`) | Answers "who owns this and who do I ask" directly from the catalog, instead of chasing people down. |
| Search | No extra work beyond writing real content — but only works well if descriptions are real, which is itself a process discipline this demo models. |

---

## Manual follow-up required on the Backstage side (item 8: one plugin beyond the core three)

This repo **cannot** install a plugin into the other, already-running
Backstage instance — that requires code changes in the Backstage repo
itself, which is out of this repo's reach. To light up one more capability
on `demo-fraud-detection-service` as a follow-up:

**Suggested plugin: GitHub Actions plugin** (`@backstage/plugin-github-actions`)
- Install and wire up the plugin in the Backstage repo (`packages/app`),
  following the plugin's own install docs — this repo cannot do that step.
- Once installed, add this annotation to
  `catalog/components/demo-fraud-detection-service/catalog-info.yaml`:
  ```yaml
  annotations:
    github.com/project-slug: demo-org/demo-backstage-capabilities
  ```
  (already present in this repo's file — the annotation is what the
  plugin reads once it's installed on the Backstage side; nothing further
  is needed in this repo).
- **Assumption to confirm:** the exact annotation key/format above is
  correct for the current version of the GitHub Actions plugin, but this
  wasn't verified against the live instance's installed plugin version —
  confirm against that plugin's own docs before relying on it in the demo.

*(Alternative: the Kubernetes plugin would need a `backstage.io/kubernetes-id`
annotation instead — same "install on the Backstage side, annotate here"
pattern, but not implemented in this repo since only one follow-up plugin
was requested.)*

---

## Explicitly out of scope

**Soundcheck** and **RBAC** are Spotify's paid/premium Backstage plugins,
not part of open-source Backstage, and are **not** demonstrated or
referenced anywhere in this repo or demo script.

---

## Tear-down (removing the demo)

Because everything was pulled in through **one** Location, removal is one
step too:

- **If registered via UI:** in Backstage, find the `Location` entity named
  `demo-backstage-capabilities-index` (or search any `demo-` entity and
  look at its ancestry) and **unregister/delete** it from the catalog. All
  entities it pulled in are removed together.
- **If registered via config:** remove the corresponding entry under
  `catalog.locations` in the Backstage repo's `app-config.yaml` and
  redeploy/restart the backend.

No other cleanup is needed since this repo never touched the Backstage
app's own code.
