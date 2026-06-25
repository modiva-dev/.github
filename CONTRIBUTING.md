# Contributing to Modiva

Thanks for your interest in improving the Modiva SDKs and tooling. This file is shared
across every repo in the [`modiva-dev`](https://github.com/modiva-dev) organization.

## The SDKs are hand-written

Modiva's SDKs are **not** generated from the OpenAPI spec. Each one is a careful,
idiomatic, hand-written port of a single specification: the
**[SDK contract](https://modiva.ai/docs)** (also kept in the main repo at
`docs/sdk-contract.md`). The Node SDK (`modiva-dev/modiva-node`) is the reference
implementation; every other language is a faithful port of it.

Because of that, any contribution must keep the SDK consistent with the contract.
Before you change behavior, read the contract end to end. When the API itself changes,
the order of operations is always:

1. Update `docs/sdk-contract.md` first.
2. Update the reference Node SDK.
3. Port the change to each other language.
4. Tick the per-SDK **parity checklist** at the bottom of the contract.

## What every SDK must implement

The contract requires all of the following, in every language:

- Config + env fallback (`MODIVA_API_KEY`, `MODIVA_BASE_URL`)
- Bearer auth on every request
- The shared error taxonomy (8 codes → typed exceptions, `requestId`)
- Retry policy (retry `429`/`5xx`, honor `Retry-After`, exponential backoff)
- Auto-pagination
- `Idempotency-Key` on create calls
- All resources defined in the contract (`connections`, `social.*`, `tools.*`)
- `webhooks.verify`
- A README covering install, auth, quickstart, webhooks, and errors
- CI that publishes on tag, and an MIT `LICENSE`

If your change touches public behavior, it must be reflected identically across the
relevant SDKs — divergence between languages is treated as a bug.

## Development workflow

1. Fork the repo and create a branch from `main`.
2. Make your change, following the existing style of that language's SDK.
3. Add or update tests. Keep dependency footprints minimal — most SDKs are
   standard-library only by design.
4. Run the repo's lint/test commands locally (see the repo README) and make sure CI
   would pass.
5. Update the `CHANGELOG.md` and the README if behavior changed.
6. Open a pull request describing **what** changed and **why**, and note which other
   SDKs need the same change for parity.

## Commit & PR conventions

- Use clear, imperative commit messages (Conventional Commits encouraged:
  `feat:`, `fix:`, `docs:`, `chore:`).
- Keep PRs focused; one logical change per PR.
- Link the related issue or discussion.

## Reporting bugs & requesting features

- **Bugs / features for a specific SDK** — open an issue on that repo.
- **API behavior or contract questions** — open a discussion in
  [orgs/modiva-dev/discussions](https://github.com/orgs/modiva-dev/discussions) or
  ask in [Discord](https://discord.gg/modiva).
- **Security issues** — do **not** open a public issue. Email **security@modiva.ai**.

## Code of conduct

Participation in this project is governed by our
[Code of Conduct](./CODE_OF_CONDUCT.md). By contributing, you agree to abide by it.

## License

By contributing, you agree that your contributions will be licensed under the **MIT
License** of the repository you're contributing to.
