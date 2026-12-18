# mindflow documentation

> Documentation version: **v1.4.0** · [View source](https://github.com/Neokil/mindflow/tree/1b89c6c553c185130c9d86984aefe28c4d1a874f/docs).

mindflow is a self-hosted infinite canvas for images, shapes, text, drawing, and conversations. Start with the section that matches what you need.

## Product

- [Product definition](https://github.com/Neokil/mindflow/wiki/product-overview): who mindflow is for and what it does.
- [Roadmap](https://github.com/Neokil/mindflow/wiki/product-roadmap): planned improvements and deferred features.

## User Docs

- [Installation and setup](https://github.com/Neokil/mindflow/wiki/user-docs-installation): Docker, TrueNAS, HTTPS, email, and initial accounts.
- [Using mindflow](https://github.com/Neokil/mindflow/wiki/user-docs-using-mindflow): canvas controls, sharing, comments, and editor control.
- [Import, export, and migration](https://github.com/Neokil/mindflow/wiki/user-docs-interoperability)
- [Interoperability test checklist](https://github.com/Neokil/mindflow/wiki/user-docs-interoperability-testing)
- [Operations](https://github.com/Neokil/mindflow/wiki/user-docs-operations): backups, restore, application upgrades, and troubleshooting.
- [Security](https://github.com/Neokil/mindflow/wiki/SECURITY): deployment boundaries, private data, and vulnerability reporting.

## Developer Docs

- [Project structure](https://github.com/Neokil/mindflow/wiki/developer-docs-architecture): domains, frontend components, and application boundaries.
- [New project standard](https://github.com/Neokil/mindflow/wiki/developer-docs-project-standard): reusable engineering baseline and agent handoff checklist.
- [Data structures](https://github.com/Neokil/mindflow/wiki/developer-docs-data-model): database ownership, tables, and canvas JSON.
- [Canvas and synchronization](https://github.com/Neokil/mindflow/wiki/developer-docs-canvas-and-sync): coordinates, saves, editor leases, media, and recovery.
- [Development workflow](https://github.com/Neokil/mindflow/wiki/developer-docs-development): local setup, changes, tests, CI, and releases.
- [Interoperability implementation](https://github.com/Neokil/mindflow/wiki/developer-docs-interoperability)
- [Native import and export](https://github.com/Neokil/mindflow/wiki/developer-docs-native-transfer): portable files, permissions, rendering, and limits.
- [Butterfly import and export](https://github.com/Neokil/mindflow/wiki/developer-docs-butterfly-import): format mapping, limits, and atomic workspace creation.
- [Branding and colors](https://github.com/Neokil/mindflow/wiki/developer-docs-branding): artwork, palette roles, theme accents, and readability.
- [Dependency updates](https://github.com/Neokil/mindflow/wiki/developer-docs-dependencies): `make upgrade` and review steps.
- [Demo recording](https://github.com/Neokil/mindflow/wiki/developer-docs-demo): regenerating the README GIF.
- [Wiki publishing](https://github.com/Neokil/mindflow/wiki/developer-docs-wiki): keeping this documentation synchronized with GitHub.

The Markdown files in [`docs/`](https://github.com/Neokil/mindflow/tree/main/docs) are the source of truth. The wiki publishes them with each release or through a manual workflow run; edit the repository files rather than the generated wiki copies.
