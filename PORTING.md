# Porting notes

## Source baseline

The port is based on SeedCrackerX 2.15.0 source supplied by the repository owner. Upstream project attribution and license must be retained.

## Required native NeoForge work

1. Replace Fabric Loom / Fabric Loader / Fabric API dependencies with the NeoForge 1.21.1 Gradle toolchain.
2. Replace the Fabric entrypoint with a NeoForge mod entrypoint and register client-only features through supported NeoForge client lifecycle hooks.
3. Port the client command registration and command implementations.
4. Replace Cloth Config Fabric and ModMenu integration with NeoForge-compatible configuration/UI integration, or document any intentionally omitted optional UI.
5. Migrate Yarn-named Minecraft references to the mappings used by the NeoForge build.
6. Review and migrate all four mixins against the 1.21.1 runtime; update the mixin config and refmap setup.
7. Verify bundled seedfinding dependencies and licensing.
8. Compile on Java 21, run a client smoke test, and publish the resulting JAR only after a successful build.

## Known upstream Fabric-specific areas

- Main Fabric ModInitializer entrypoint and Fabric loader access
- Fabric client command registration
- Fabric-specific ModMenu and Cloth Config integration
- Fabric event hooks and four mixins
- Yarn 1.21.1 mappings

## Release rule

Do not publish the upstream Fabric JAR under a NeoForge filename. A release must contain a JAR produced by the NeoForge build and a successful build result.