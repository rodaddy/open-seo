# open-seo

This repo has upstream contributors outside the fleet. Fleet agents only: Development-wide rules are in \_base.md (always loaded) and Development/AGENTS.md (read it, Codex and Antigravity do not load it from this repo).

Forge remote: `https://git.rodaddy.live/rtech/open-seo.git`. CI: `.forgejo/workflows/ci.yml` runs `pnpm run ci:check`, `pnpm run test:ci`, the worker build (`pnpm vite build`), then the website type check (`pnpm --dir web run types:check`) and build (`pnpm --dir web run build`), on pull requests and pushes to main.

Commands: `pnpm run test` (vitest), `pnpm run lint` (oxlint, type-aware), `pnpm run build` (vite build + tsc), `pnpm run test:e2e` (playwright).

## Engineering principles

- Search for existing implementations and installed libraries before creating new helpers or abstractions.
- Keep product data normalized and relationships explicit. Do not encode relational data in JSON or text merely to avoid joins.
- For new application-backed backend functionality, default to: TanStack server function → service → repository.
- Keep schema changes, queries, and mutations compatible with both SQLite and Postgres.
- Use Zod to validate untrusted data and narrow runtime values at trust boundaries.
- Prefer idiomatic TanStack Query, Router, and Form patterns for server state, routing, and submitted forms.

## Testing

- Test behavior at the public entry point. Assert argument forwarding to a mocked collaborator only when that mapping is the contract (billing params, telemetry events).
- Statically import the module under test. `vi.mock` is hoisted, so per-test `await import()` and `vi.resetModules()` are banned unless module-level state must reset. Comment why.
- Never re-declare a production class in a test. Import the real one. If the module is too heavy to import, move the class to a leaf module first (see `ga4Errors.ts`, `gscErrors.ts`).
- `beforeEach` sets default mock return values only. Vitest's `clearMocks` already resets call state, so no `mockReset`/`mockClear`.
- Fixtures contain only the fields the test asserts on or the types require. Shared shapes get a factory with overrides (see `ga4-test-fixtures.ts`, `tool-test-support.ts`).
- One test per invariant. Don't re-test Zod or a library, and don't repeat an output-schema round-trip in every happy path.
- A fixture longer than its test's assertions is a smell.
- Don't mock ORM builder chains. Test repositories through services or real SQL evaluation. Chain mocks break on refactors that change no behavior.

## Log papercuts

Log small, non-blocking repository friction (a retried tool call, confusing setup step, flaky command, stale cache, misleading error) with the `papercuts` skill, appended to `.agents/PAPERCUTS.md`. Real bugs are not papercuts. Sensitive data must never be logged. Do not mine an entire session for papercuts or start a broad cleanup unless the user explicitly asks.

## Preserve review learnings

After a verified review finding, use `maintain-greptile-rules` only when it exposes a recurring or high-risk invariant that `.greptile/` and automated checks do not capture.

Changes to `.greptile/**`, `AGENTS.md`, `.agents/skills/**`, and `.github/**` alter the review control plane and need explicit maintainer review. CODEOWNERS requests it. Maintainers should turn on GitHub's code-owner approval requirement and keep a minimal org-enforced Greptile baseline for external-contribution, secret, auth, billing, CI, and rule-tampering risks. Agents report an unverified or missing baseline. Repository-specific review rules live in `.greptile/`. Agents must not mutate Greptile dashboard or organization rules without explicit user authorization.
