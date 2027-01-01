# CI audit — bucharest-weather-cli

Last detected failure: build: SyntaxError: Cannot use import statement outside a module

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (JavaScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
