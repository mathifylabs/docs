# Mathify API Docs

Documentation for the [Mathify](https://mathify.dev) API, published at [mathify.dev/docs](https://mathify.dev/docs).

Covers authentication, the core generation flow (projects, messages, fragments), quality evals, background music, and n8n automation examples. The [API Reference](https://mathify.dev/docs/api-reference) is generated from `openapi.json`.

## Structure

- [`introduction.mdx`](introduction.mdx) — what Mathify is and how the API fits together
- [`quickstart.mdx`](quickstart.mdx) — get an API key and make your first request
- [`authentication.mdx`](authentication.mdx) — auth scheme and API key usage
- [`errors.mdx`](errors.mdx) — error codes and handling
- [`n8n-examples.mdx`](n8n-examples.mdx) — automation examples using n8n
- [`openapi.json`](openapi.json) — source of truth for the API Reference tab
- [`docs.json`](docs.json) — site navigation, theme, and config

## Local development

This site is built on [Mintlify](https://mintlify.com). Install the CLI to preview changes locally:

```bash
npm i -g mint
```

Run from the root of this repo (where `docs.json` lives):

```bash
mint dev
```

Preview at `http://localhost:3000`.

## Publishing

Changes are deployed automatically to [mathify.dev/docs](https://mathify.dev/docs) after pushing to the default branch.

## Troubleshooting

- Dev environment not starting: run `mint update` to get the latest CLI.
- Page loads as 404: confirm you're running `mint dev` in the folder containing `docs.json`.
