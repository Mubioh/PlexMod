# Building PlexMod

This guide describes how to build PlexMod from source.

## Requirements

Use the Java and Gradle versions specified by the repository's build configuration and the documentation for the target Minecraft/mod-loader version.

The Gradle Wrapper (`gradlew` on macOS/Linux or `gradlew.bat` on Windows) is the recommended way to run Gradle tasks.

## Clone the repository

```bash
git clone https://github.com/Mubioh/PlexMod.git
cd PlexMod
```

## Build

On Windows:

```powershell
.\gradlew.bat build
```

On macOS or Linux:

```bash
./gradlew build
```

The exact tasks and output locations depend on the project's Gradle configuration. Confirm the generated artifact path in the build output rather than assuming it is the same for every branch.

## Clean build

On Windows:

```powershell
.\gradlew.bat clean build
```

On macOS or Linux:

```bash
./gradlew clean build
```

## Troubleshooting

- Confirm that the installed JDK matches the project's requirements.
- Use the repository's Gradle Wrapper.
- Check that dependency downloads have completed.
- Read the full Gradle error output; the final error line may not identify the original cause.
- If a build fails only on one target, record the Minecraft version, mod loader and task that failed.

Do not commit local build output unless the project explicitly requires generated artifacts to be tracked.
