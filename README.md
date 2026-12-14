# MineColonies Clipboard Pro

Standalone NeoForge 1.21.1 add-on project for MineColonies.

## Source

The repository includes `CitizenSupplyAssistant-source.zip` in its root. The GitHub Actions workflow extracts the `csa/` Gradle project from that archive.

## Build requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- MineColonies and its required companion mods
- Gradle 8.10 (used by the CI workflow)

## Build

Push a change to the source ZIP or build workflow, or manually run **Build MineColonies Clipboard Pro** from the Actions tab. The workflow extracts the source and runs `gradle build`.

## Build output

A successful run uploads `citizensupplyassistant-jar` as a downloadable workflow artifact. The source archive documents several MineColonies and BlockUI integration calls as unverified; a successful compile still needs in-game testing.