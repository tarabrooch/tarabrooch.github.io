# Prisma site (legacy)

The static front end of Prisma, Tara Brooch's first order and payments system: pages for orders,
payments, cortes and jewelers (`pedidos.html`, `pagos.html`, `cortes.html`, `joyeros.html`, …,
`js/`, `css/`), calling AWS Lambdas in `lambda/` (orders, payments, cortes, gold movements, a
Shopify webhook). Published by GitHub Pages at tarabrooch.github.io.

**It is superseded by oficina** (`tarabrooch/oficina`). Only fix what still runs here; build
anything new in oficina.

**This repository is public.** Nothing secret may ever be committed: no API keys, tokens, Lambda
URLs with credentials, customer data or exports.

How work is done here (issue → branch → merge, docs in every commit) is in
`.claude/rules/solo-workflow.md`, which loads automatically. **The default branch is `master`**:
read `main` in that file as `master`.

## Commands

There is no build, lint or test suite. Before merging, run `node --check` on every changed `.js`
or `.mjs` file, and open the changed pages with `npx serve .`.

## Deploy

- **Pages:** merging into `master` publishes the site. Confirm with
  `gh api repos/tarabrooch/tarabrooch.github.io/pages/builds/latest --jq .status`.
- **Lambdas:** deployed by hand, as in `deploy_readme.md` (zip with Linux paths, then
  `aws lambda update-function-code`). Ask the owner before deploying.

## Cloud sessions

The cloud environment may carry AWS credentials. Reading a Lambda's configuration or logs is fine;
invoking one or changing its configuration is a production write: ask first.

## Guardrails

- Public repo: scan every diff for secrets before merging, including JSON test events.
- The pages call live Lambdas; a change to a request shape must ship with the matching Lambda.

## Language

UI copy is Spanish (es-MX). Code, docs, commits and issues are in English.
