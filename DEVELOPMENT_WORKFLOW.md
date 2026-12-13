# KenCraft development workflow

## Single source of truth

- `main` is the canonical integration branch for the Forge 1.21.1 project.
- `.github/workflows/build-kencraft.yml` is the only GitHub Actions workflow.
- CI runs for pull requests targeting `main`, pushes to `main`, and manual dispatches.
- Do not add a parallel Forge/NeoForge build workflow. The canonical workflow checks that no second workflow file has been added.

## Safe change process

1. Create a feature branch from the latest `main`.
2. Keep all related code, resource, and build changes on that branch.
3. Open or update a pull request targeting `main`; let the canonical workflow validate that branch.
4. Merge the pull request before starting work from a different branch or changing the build configuration.
5. Do not treat an artifact produced from a feature branch as integrated into `main`. Only the merged commit on `main` is the shared project state.

## Forge source synchronization

- `src/main/java` remains the reference source tree.
- `src/forge/migrated/java` contains the Forge 1.21.1 implementation used by the build.
- Every non-overridden migrated source must remain byte-for-byte synchronized with its reference file.
- Intentional Forge-specific exceptions must be listed in `FORGE_SOURCE_OVERRIDES.md`.
- Gradle makes `verifyForgeMigrationSources` a prerequisite of `compileJava`; unsynchronized or missing migrated files fail CI.

## Artifact validation

The canonical workflow validates the Forge JAR, mod metadata, embedded Player Animator integration, registered entity renderers, animation clips, model JSON, and PNG resources. It rejects ambiguous production JARs and uploads one artifact named `Kencraft-Ver<run number>`.
