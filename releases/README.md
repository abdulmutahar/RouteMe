# Release management

Publish APK builds as assets attached to GitHub Releases rather than committing large APK files to normal Git history.

## Release checklist

1. Confirm the APK is the intended build and comes from a trusted build process.
2. Verify whether it is a debug or release build.
3. Test the app on appropriate devices.
4. Confirm version number and compatibility details.
5. Create a GitHub Release with a version tag, such as `v1.0.0`.
6. Attach the APK file to the release.
7. Add release notes with verified changes and known issues.
8. Update `CHANGELOG.md`.

## APK note

The originally supplied file was named `app-debug.apk`, which suggests it may be a debug build. Confirm with the developer that it is suitable for public distribution before describing it as a production release. A production release should use the project's intended release signing and build process.

## Release page

https://github.com/abdulmutahar/RouteMe/releases
