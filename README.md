# MineColonies Clipboard Pro

Standalone NeoForge 1.21.1 add-on project for MineColonies.

## Source archive needed

Add the uploaded `CitizenSupplyAssistant-source.zip` file to the repository root. The current repository does not contain that archive yet, so the build workflow will not start until the ZIP is committed.

## Build requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- MineColonies and its required companion mods

## Build

After `CitizenSupplyAssistant-source.zip` is committed, GitHub Actions automatically extracts the `csa/` project and runs `gradle build`. You can also start the workflow manually from the Actions tab.

## Build output

A successful run uploads `citizensupplyassistant-jar` as a downloadable workflow artifact. The first compile may expose MineColonies or BlockUI API mismatches; the source archive marks several integration calls as unverified.