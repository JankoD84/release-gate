# Contributing to Release Gate

Thank you for helping improve Release Gate, an MIT-licensed, agent-native release evidence and decision tool.

## Getting started

Read the [README](README.md), [Code of Conduct](CODE_OF_CONDUCT.md), [roadmap](ROADMAP.md), and [license](LICENSE). Use GitHub issues to discuss substantial changes before implementation. Small documentation fixes are welcome directly as pull requests.

Use Node.js 24 or newer. From a fork or local clone, run:

```bash
npm ci
npm run dev
```

Open the local Next.js application at http://localhost:3000. Before submitting a code change, run:

```bash
npm run lint
npm test
npm run build
```

Documentation-only changes should be checked for accuracy, formatting, and working links. If any relevant check cannot run, explain why in the pull request.

## Contribution workflow

1. Fork the repository or create a feature branch from current main if you have write access.
2. Keep changes focused and add tests for behavioral changes.
3. Document changes to public behavior and assumptions.
4. Open a pull request describing the problem, solution, validation, and any remaining risks.
5. Address review feedback; maintainers decide whether to merge.

## Architectural and safety boundaries

- Preserve explicit LIVE and DEMO evidence modes; do not silently substitute synthetic evidence for unavailable live data.
- Missing evidence must never be treated as a successful check.
- Preserve deterministic recommendations and explicit human authority over final decisions.
- Public repository integrations must remain read-only unless a separately reviewed design explicitly changes that contract.
- Do not introduce credentials, private repository data, customer information, or secrets into examples, logs, or commits.
- Keep provider-specific behavior and evidence provenance explicit.
- Discuss new dependencies, permissions, external services, and changes to decision semantics before implementing them.

## Bug reports and security

Include reproducible steps, expected and actual behavior, environment details, and sanitized evidence. Never publish tokens or sensitive information. For suspected security vulnerabilities, contact founder@dulvarn.com privately.

## License and community

Contributions are intended for distribution under the repository's MIT license. Submit only material you have the right to contribute. Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).
