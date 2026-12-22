# Project memory

## Product intent & audience

- Project is a web application whose build lives in a `ui/` subfolder; the deploy pipeline runs its build command from the project root.
- App produces four interface pages: `get-me`, `issue-write`, `pr-write`, `pr-edit` — suggests a GitHub/AI-assistant-style tool (get user info, write issues, write/edit PRs).

## Brand personality & voice

- No explicit brand context inferred yet.

## Visual design & UX direction

- No explicit design context inferred yet.

## Decisions, constraints & rationale

- Root `package.json` was missing and caused deploy failure (ENOENT); a root-level package file was added that forwards the build into `ui/`.
- Build was verified end to end: installs UI deps, runs tests, outputs the four pages to the location the server reads.
- Node version mismatch: app declares a newer Node than the build environment; warning only, build succeeds. Treat as known, non-blocking.

## Open questions & assumptions

- Server-side code (outside `ui/`) presumably consumes the built page output; exact consumption path not yet confirmed.
- Whether the Node version warning should be resolved (pin engine or bump runtime) is unresolved.