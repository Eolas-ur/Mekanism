# Mekanism Minecraft Mod

## Overview

Mekanism is a Minecraft mod for Minecraft 1.21.1 using the NeoForge modding framework. It adds high-tech machinery, tools, armor, and weapons to Minecraft. This is a pure Java/Gradle project — it produces `.jar` files and has no web frontend or backend server.

## Project Structure

- `src/main/` - Core Mekanism mod code
- `src/api/` - Mekanism API (for other mod developers)
- `src/additions/` - Mekanism: Additions sub-mod
- `src/generators/` - Mekanism: Generators sub-mod
- `src/tools/` - Mekanism: Tools sub-mod
- `src/datagen/` - Data generators for game assets
- `src/gameTest/` - Minecraft game tests
- `src/test/` - Unit tests
- `annotation-processor/` - Custom annotation processor
- `buildSrc/` - Custom Gradle build logic

## Build System

- **Build tool**: Gradle 9.0.0
- **Java version**: 21 (OpenJDK 21.0.7)
- **Framework**: NeoForge 21.1.200 (Minecraft 1.21.1)

## Building

The "Build Mekanism" workflow runs `./gradlew build --no-daemon` with `JAVA_HOME` pointing to OpenJDK 21.

Built artifacts are output to `build/libs/`:
- `Mekanism-<version>.jar` - Main mod
- `MekanismAdditions-<version>.jar` - Additions sub-mod
- `MekanismGenerators-<version>.jar` - Generators sub-mod
- `MekanismTools-<version>.jar` - Tools sub-mod
- `Mekanism-all-<version>.jar` - All-in-one jar

## Environment

- Java 21 installed via Nix package `jdk21`
- `JAVA_HOME=/nix/store/k95pqfzyvrna93hc9a4cg5csl7l4fh0d-openjdk-21.0.7+6`

## Dependencies

Key mod dependencies are managed via Gradle and NeoForge's moddev plugin. See `gradle.properties` for version pinning.
