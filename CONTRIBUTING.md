# Contributing to PlexMod

Thank you for your interest in contributing to PlexMod. Contributions from players, testers, designers and developers help keep the project useful and maintainable.

Please read this guide before opening an issue or pull request.

## Ways to contribute

You do not need to submit code to help the project. Useful contributions include:

- Reporting reproducible bugs.
- Testing releases against supported Minecraft versions and mod loaders.
- Improving documentation and installation instructions.
- Suggesting features with a clear use case.
- Reviewing proposed changes.
- Submitting focused bug fixes or features.

## Before you start

1. Search existing issues and pull requests to avoid duplicating work.
2. Check the roadmap and current project status.
3. For substantial changes, open an issue or discussion first so the proposed approach can be discussed.
4. Keep contributions focused. Large changes are easier to review when divided into logical steps.

## Reporting bugs

Use the bug report issue template. Include:

- PlexMod version.
- Minecraft version.
- Mod loader and version.
- Operating system, if relevant.
- Steps to reproduce the problem.
- Expected behaviour and actual behaviour.
- Relevant logs or screenshots, with private information removed.

A report that can be reproduced is much easier to investigate.

## Suggesting features

Use the feature request template. Explain the problem the feature would solve, who would benefit and how you imagine it working.

Feature requests are proposals, not commitments. The maintainers may ask questions, suggest a different approach or decide that a feature is outside the project's scope.

## Making code changes

1. Fork the repository.
2. Create a branch with a descriptive name, such as `fix/chat-formatting` or `docs/installation-guide`.
3. Make the smallest coherent change that addresses the issue.
4. Follow the existing code style and conventions.
5. Run the relevant build and checks.
6. Update documentation when behaviour, setup or supported versions change.
7. Open a pull request against the appropriate base branch.

Do not include unrelated formatting changes or generated build output.

## Pull request expectations

A pull request should:

- Explain what changed and why.
- Link the related issue or discussion, if one exists.
- Describe how the change was tested.
- Identify affected Minecraft versions and mod loaders.
- Include screenshots or logs when they help reviewers.
- Be limited to one logical change where practical.

Maintainers may request revisions before merging. Please be patient and constructive during review.

## Compatibility and testing

Changes that affect version-specific code should identify the affected version and loader. Do not claim that a change works across all supported versions unless it has been checked on those versions.

See [TESTING.md](TESTING.md) for the project's testing expectations.

## Documentation contributions

Documentation fixes are welcome. Please use clear language, keep instructions current and avoid presenting planned features as released functionality.

## Code of Conduct

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions

For general help, see [SUPPORT.md](SUPPORT.md). For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.
