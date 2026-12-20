# GateMonitor contributor guide

Read [AGENTS.md](AGENTS.md) for the detailed repository instructions.

Keep Angular and Blazor behavior aligned. Preserve the Remootio public interfaces. Never commit real
gate credentials or issue device commands during validation.

## Verification

Run `dotnet build dotnet/GateMonitor.slnx -warnaserror` and
`dotnet test dotnet/GateMonitor.slnx --no-build`. In angular, run npm ci, npm run buildService, npm
run build and npm test -- --watch=false. Install Playwright Chromium first. Main publishes NuGet and
npm packages through dotnet-release.yml.

## Pull requests

Use a branch named `work/<description>` and target `main`. Dependabot may use its own branches. Keep
documentation and tests with the change. Run
`npx --yes markdownlint-cli2@0.25.0 "**/*.md" ".github/**/*.md"` before submitting. Wait for all
required checks and resolve review conversations. Leave merges, tags and production releases to the
maintainer and configured automation.
