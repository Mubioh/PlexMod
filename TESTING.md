# Testing and Compatibility

Testing helps ensure that changes do not introduce regressions for PlexMod users.

## Before testing

Record:

- PlexMod branch, version or commit.
- Minecraft version.
- Mod loader and loader version.
- Java version.
- Operating system.
- Other installed mods that may affect the result.

## Build checks

Run the relevant Gradle build and verification tasks for the target branch. Record the exact commands and whether they passed.

## In-game checks

Where a change affects in-game behaviour, test it in the relevant Minecraft environment.

A useful test report describes:

1. The environment used.
2. The steps performed.
3. The expected result.
4. The actual result.
5. Whether the issue is reproducible.

## Compatibility claims

Only mark a Minecraft version/mod-loader combination as supported after it has been built and meaningfully tested.

A successful compilation alone does not prove that a feature works correctly in-game.

## Regression testing

When fixing a bug, try to reproduce the original problem before the fix and verify that it no longer occurs afterwards.

Check related functionality that could be affected by the change.

## Reporting results

Include relevant test results in pull requests and release notes. Be clear about combinations that were not tested or remain experimental.
