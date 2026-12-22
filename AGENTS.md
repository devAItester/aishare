# Agent instructions

## GitHub usage and billing guardrails (mandatory)

- Treat all GitHub quotas as user-controlled resources, including included Actions minutes, AI credits, storage, and compute. Do not consume them for speculative work, routine checks, redundant tests, or experiments.
- Never create, enable, modify, dispatch, rerun, or trigger GitHub Actions workflows or hosted runners without the user's explicit prior approval for that specific work. Do not add automatic push, pull-request, or scheduled CI triggers by default.
- Never start Codespaces or enable paid build/deploy services, package or LFS storage, paid third-party APIs, or other potentially billable resources without first explaining the purpose and likely cost and obtaining explicit approval.
- Prefer minimal local verification. Inspect the current state first, run only the checks needed to answer the specific question, and do not substitute paid CI for checks that can be performed locally.
- A small charge or usage within an included quota is still unauthorized unless the user has explicitly approved it. When approval is absent, do not run the operation.
