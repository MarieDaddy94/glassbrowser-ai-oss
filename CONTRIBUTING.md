# Contributing to GlassBrowser AI OSS

Thanks for contributing.

## Prerequisites
- Node.js 20+
- npm 10+
- Python 3.11+ (only if using MT5 bridge)

## Local setup
1. Fork and clone your fork.
2. Create local env file from template:
   - `cp .env.example .env.local` (or copy manually on Windows)
3. Install dependencies:
   - `npm install`
4. Run app:
   - `npm run electron:dev`

## Branch and commit workflow
1. Create a feature branch from `main`:
   - `feature/<short-name>` or `fix/<short-name>`
2. Keep PRs focused and small when possible.
3. Use clear commit messages describing behavior change.

## Validation before PR
Run all required checks:
- `npm test -- --runInBand`
- `npm run build`
- `npm run release:validate`

## Pull request checklist
- [ ] Changes are scoped to one problem/theme
- [ ] Tests added/updated for behavior changes
- [ ] No secrets/tokens committed
- [ ] Docs updated if user-facing behavior changed

## Reporting security issues
Do not open public issues for sensitive vulnerabilities. See `SECURITY.md`.
