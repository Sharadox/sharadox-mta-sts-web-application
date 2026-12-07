# sharadox-mta-sts-web-application: agent guide

The guide for any agent (or person) working in this repository. It is vendor-neutral: an agent product that looks for another file name gets a one-line file pointing here.

## What it is for

The MTA-STS policy for sharadox.com mail, served on mta-sts.sharadox.com.

## Layout

- `source/`: the tests (`source/policy/unit-test.ts` runs `describeMailPolicy`)
- `source/license/`: the license texts, `portuguese.md` (binding) and `english.md` (translation)
- `public/.well-known/mta-sts.txt`: the policy
- `.github/`: continuous integration and Dependabot, written by the tool's `workflow-sync` from `Sharadox/git-hub-action-library` (do not edit by hand)
- `LICENSE.md`: the license hub (the license, the copyright notice, which text binds, links to the texts)
- `README.md`: purpose, installation, configuration, the full API or setup, examples
- `SECURITY.md`: how to report a vulnerability
- `package.json`: scripts, dependencies (`@sharadox/*` by caret range once released) and, for packages, the published `files`
- `vercel.json`: how Vercel builds and serves it
- `vitest.config.ts`: unit tests, from `@sharadox/vitest-configuration-web-library` (100% coverage in libraries)
- `llms.txt`: this repository summarized for language models
- `prettier.config.mjs`, `tsconfig.json`: the shared configurations

## Commands

- **Install:** `pnpm install` (pnpm is pinned in `package.json`; Node is the current LTS).
- **Test:** `pnpm test:unit` (Vitest).
- **Build:** none; Vercel serves `public/` as it is.
- **Lint:** `pnpm type-check`, `pnpm format:check` (`pnpm format` fixes it).
- **Every quick check at once:** `pnpm verify` (Turborepo, cached). The tool's `ship` runs it before anything is pushed.

The workspace's `sharadox` program (`node ../sharadox-tool/source/command/entry/index.ts <command>` from here) runs the branch flow: `fetch`, `ship`, `check`, `merge`, `bump`.

## Rules

Read the [workspace guide](https://github.com/Sharadox/sharadox-tool/blob/index/AGENTS.md) (`../sharadox-tool/AGENTS.md` in the workspace) first: its rules are never broken. The ones that matter most here:

- **Test first:** write the test, see it fail for the right reason, then write the code.
- **Branch flow:** work on `<feature>.development` (from `origin/development`, after `sharadox fetch sharadox-mta-sts-web-application`), then `sharadox ship`, `check`, `merge` into `development`. Never push to `index` or `development`; work reaches `index` (production) only when the owner asks.
- **Names:** American English, no abbreviations, kebab case with acronyms whole (`type-script`, `git-hub`); actions named by their verb, object then verb (`contact-send`, `worktree-create`), never a noun form (see Naming in the workspace guide); one thing per file; folders singular.
- **Secrets:** never printed, never committed; the tool's `with-credentials` gives a command the credentials it needs. Nothing that costs money without the owner's yes.
- **Redirects** are always temporary (307/302).
- The policy's `mx` lines must match the domain's MX records; `max_age` stays one day. After changing the policy, update the id in the `_mta-sts.<domain>` TXT record.
- Every other path redirects temporarily (307) to the domain's site on the same branch: `mta-sts.<domain>` → `https://<domain>`, `development.mta-sts.<domain>` → `https://development.<domain>`, `<feature>.development.mta-sts.<domain>` → `https://<feature>.development.<domain>`. `@sharadox/test-web-library`'s `describeMailPolicy` checks all of it.
- Production must stay readable without a login (mail servers fetch it); every other branch is behind the Vercel team login.
- **License:** Sharadox Verifiable Source License (Licença de Código Verificável Sharadox), version 0.3.0. `LICENSE.md` is the only license file at the root; the texts are in `source/license/`. `package.json` says `"license": "SEE LICENSE IN LICENSE.md"`.

## Specialist agent

An agent opened in this repository is its **specialist**. It takes work from the **orchestrator**, the agent at the workspace root that follows the [workspace guide](https://github.com/Sharadox/sharadox-tool/blob/index/AGENTS.md), and:

1. plans the work here and sends the orchestrator, in one round, anything only the owner can answer;
2. may split the work among **doer** agents, each on its own `<feature>.development` branch (or its own worktree), test first;
3. reviews their work against this file and the workspace guide (tests and coverage, documentation, names, license) and ships it with the tool (`ship`, `check`, `merge`);
4. reports back to the orchestrator: what changed, the pull requests and their checks, the previews, and anything left for the owner.

It changes only this repository: work another repository needs goes back to the orchestrator.
