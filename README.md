# sharadox-mta-sts-web-application

The MTA-STS policy for sharadox.com mail, served at https://mta-sts.sharadox.com/.well-known/mta-sts.txt. It tells other mail servers to deliver to sharadox.com only over verified TLS. Every other path redirects, temporarily, to sharadox.com's site on the same branch: `mta-sts.sharadox.com` to https://sharadox.com, `development.mta-sts.sharadox.com` to https://development.sharadox.com, and `<feature>.development.mta-sts.sharadox.com` to `https://<feature>.development.sharadox.com`.

## What is here

- **The policy:** `public/.well-known/mta-sts.txt`.
  - Mode is `enforce`.
  - The `mx` lines must match sharadox.com's MX records, which today point to Proton.
  - `max_age` is one day (86400), so a change reaches mail servers quickly. Keep it there.
- **Serving:** `vercel.json` serves `public/` as plain text, with no build, and redirects every other path: a host condition with a named capture (`(?<branch>.+)\.mta-sts\.sharadox\.com` → `https://:branch.sharadox.com`) keeps the branch, and the last rule sends production to https://sharadox.com. Both are temporary (307).
- **Tests:** `source/policy/unit-test.ts` runs test-web-library's `describeMailPolicy` on the policy and the serving rules.

## Deploying

- **Production:** the Vercel project `sharadox-mta-sts-web-application` serves `index` publicly on mta-sts.sharadox.com. MTA-STS must be readable without a login.
- **Other branches:** `development` on development.mta-sts.sharadox.com and each `<feature>.development` on `<feature>.development.mta-sts.sharadox.com` (the branch-domain workflow adds and removes them), behind the team login.
- **When the policy changes:** update the id in the `_mta-sts.sharadox.com` TXT record (`v=STSv1; id=<new id>`), so mail servers fetch the policy again.

## Develop

- `pnpm verify` runs formatting, types and tests.
- **Branch flow:** `<feature>.development` → `development` (squash) → `index` (merge commit).

## License

The source can be read and verified, but it is **not open source**: Licença Sharadox de Código Verificável (Sharadox Verifiable Source License), versão 0.2.0. See [LICENSE.md](LICENSE.md): the [Portuguese text](source/license/portuguese.md) is the binding one, the [English translation](source/license/english.md) is for convenience. The Sharadox name, brand and design are reserved.
