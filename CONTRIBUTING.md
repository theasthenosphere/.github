# Contributing to Asthenosphere projects

Contributions are evaluated on demonstrated behavior, clarity, reproducibility, and respect for the project's stated scope. Follow the repository's own contribution instructions and access restrictions first.

## Before proposing a change

- Read the project's README, license, and documented architecture or test requirements.
- For a new feature or significant design change, discuss the purpose and boundaries with the maintainer before investing in a large implementation.
- Keep each pull request focused. Avoid unrelated formatting, dependency, generated-file, or architecture changes.
- Preserve existing provenance and license notices. Identify any external source or dependency you introduce.

## Evidence and review

- Describe what changes, why it matters, and what remains out of scope.
- Pin the revision and relevant toolchain or environment. Include the commands, inputs, expected results, and observed results needed to reproduce the evidence.
- Run the relevant existing tests and add a regression test for a corrected defect when practical. State which tests were not run and why.
- Distinguish native execution from interpretation, mocked or synthetic fixtures from end-to-end measurements, and experimental findings from established capabilities.
- Do not remove checks, weaken fail-closed behavior, or replace unsupported functionality with an opaque workaround merely to make a test pass. Explain any necessary change to a trust or verification boundary.
- Never include credentials, private data, private model weights, unreleased source, or private research links in public contributions.

AI-assisted contributions are welcome where the project's access and contribution rules allow them. Disclose material AI assistance in the PR, identify the parts you validated, and take responsibility for the submitted changes. Review generated code, tests, and claims rather than treating tool output as proof.

Maintainers decide whether and when to merge a contribution. Passing CI is helpful evidence, not automatic acceptance. Use the pull request template and respond constructively to review.
