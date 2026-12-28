# Gradle authentication

This project's Morphe settings plugin requires GitHub Packages credentials during configuration, even when dependencies are cached.

1. Create a GitHub classic personal access token with the `read:packages` scope.
2. Add `gpr.user` for your GitHub username and `gpr.key` for the token to your user-level Gradle properties file. On Windows, the default path is `%USERPROFILE%\.gradle\gradle.properties`. If you set `GRADLE_USER_HOME`, use `gradle.properties` in that directory.
3. Keep the file outside the repository and restrict access to your user account and any build service that needs it.

The settings also accept the `GITHUB_ACTOR` and `GITHUB_TOKEN` environment variables. Gradle properties take precedence. GitHub CLI login does not configure these values.

From the repository root, check configuration without building a bundle:

```powershell
.\gradlew.bat --no-daemon --console=plain help
```

If authentication fails, check that the token is valid and can read the required packages. `--offline` does not replace authentication.

## GitHub Actions

The workflows use the built-in `GITHUB_ACTOR` and `GITHUB_TOKEN`; the workflow token needs read access to Morphe's packages.

A release is triggered by pushing a commit to `main` whose first line is `[release X.Y.Z]`. Before pushing it, set the same version in `gradle.properties` and `patches-bundle.json`, update the bundle download URL to `https://github.com/sheepymeh/gmaps-patches/releases/download/vX.Y.Z/patches-X.Y.Z.mpp`, and regenerate and commit `patches-list.json` and the README patch list. The workflow builds the `.mpp` bundle and publishes it as a GitHub Release asset tagged `vX.Y.Z`.
