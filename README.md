# MineColonies Clipboard Pro

Standalone NeoForge 1.21.1 add-on project for MineColonies.

## Source archive

The source project is stored in `CitizenSupplyAssistant-source.zip`. The GitHub Actions build workflow extracts it and runs the Gradle build from the `csa/` project directory.

## Build requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- MineColonies and its required companion mods

## Build output

The workflow uploads the resulting mod JAR as a GitHub Actions artifact named `citizensupplyassistant-jar`.

**Build status:** pending the first CI run. The source archive's own README notes that its MineColonies and BlockUI API calls still require compilation and in-game verification.