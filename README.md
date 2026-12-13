# CoderCoco Studios docs

The combined documentation site for CoderCoco Studios projects, built with [Mintlify](https://mintlify.com) and published at [https://coder-coco.mintlify.app](https://coder-coco.mintlify.app).

## How it works

Each project keeps its docs in a `mintlify/` folder in its own repository. The [Mintlify multi-repo action](https://github.com/mintlify/multirepo-action) copies those folders into this repository and generates `docs.json` from `docs.base.json`.

| Project repository | Folder here | URL path |
| --- | --- | --- |
| `codercoco-studios/hyveon` | `hyveon/` | `/hyveon` |
| `codercoco-studios/cohost` | `cohost/` | `/cohost` |
| `codercoco-studios/canon` | `canon/` | `/canon` |
| `codercoco-studios/stream-scripts` | `stream-scripts/` | `/stream-scripts` |
| `codercoco-studios/claude-plugin-marketplace` | `plugins/` | `/plugins` |

The sync runs every hour, on demand, when a project repository sends a `docs-updated` event, and when `docs.base.json` or the sync config changes. It pushes directly to `main`.

## What to edit where

- **Project docs**: edit them in the project's repository, under `mintlify/`. Never edit the synced folders here; the next sync overwrites them.
- **Site settings and top-level navigation**: edit `docs.base.json`. Never edit `docs.json`; it is generated.
- **Home page**: edit `index.mdx` here.
- **Sources list**: edit `.github/mintlify-multirepo.yml`.

## Setup checklist

1. If any project repository is private, add a repository secret `DOCS_SYNC_TOKEN`: a fine-grained personal access token with **Contents: read** on every project repository.
2. If `main` is protected, allow GitHub Actions to push to it, or switch the workflow to `mode: pull-request`.
3. In each project repository, add a `DOCS_DISPATCH_TOKEN` secret (a fine-grained token with **Contents: write** on `codercoco-studios/docs`) so it can trigger a sync.
4. Run **Aggregate docs** from the Actions tab once every project has a `mintlify/docs.json`. The sync fails while any listed project is missing one.

## Local preview

```bash
npm i -g mint
mint dev
```
