# sharadox-mta-sts-web-application: agent guide

Read the workspace guide first, [`../sharadox-tool/AGENTS.md`](https://github.com/Sharadox/sharadox-tool/blob/index/AGENTS.md): its rules are never broken, and its topic files in `../sharadox-tool/agent/topic/` (`site.md`, `domain.md`, `engineering-standard.md`, and `application.md` for anything people sign in to here) hold the details. This file holds only what is particular to this repository.

## What it is for

The MTA-STS policy for sharadox.com mail, served on mta-sts.sharadox.com.

## Layout

The standard layout (see `engineering-standard.md`), and:

- `source/`: the tests (`source/policy/unit-test.ts` runs `describeMailPolicy`)
- `public/.well-known/mta-sts.txt`: the policy
- `prettier.config.mjs`, `tsconfig.json`: the shared configurations

## Commands

`pnpm install`, then `pnpm verify` runs every quick check (format, lint, type check, unit tests, build); `ship` runs it before pushing. Also:

- **Test:** `pnpm test:unit` (Vitest).
- **Build:** none; Vercel serves `public/` as it is.
- **Lint:** `pnpm type-check`, `pnpm format:check` (`pnpm format` fixes it).

## Particular to it

- The policy's `mx` lines must match the domain's MX records; `max_age` stays one day. After changing the policy, update the id in the `_mta-sts.<domain>` TXT record.
- Every other path redirects temporarily (307) to the domain's site on the same branch: `mta-sts.<domain>` → `https://<domain>`, `development.mta-sts.<domain>` → `https://development.<domain>`, `<feature>.development.mta-sts.<domain>` → `https://<feature>.development.<domain>`. `@sharadox/test-web-library`'s `describeMailPolicy` checks all of it.
- Production must stay readable without a login (mail servers fetch it); every other branch is behind the Vercel team login.

## Specialist

An agent opened here is this repository's specialist (the workspace guide's "Agents and worktrees"): it changes only this repository, ships with `ship`, `check` and `merge`, and reports back to the orchestrator.

## License

Sharadox Verifiable Source License (Licença de Código Verificável Sharadox), version 0.3.0 (`LICENSE.md`; see `license.md`).
