# Release management

Publish APK files as assets attached to GitHub Releases.

1. Verify that the build is the intended version.
2. Test it appropriately before publishing.
3. Create a GitHub Release with a version tag such as `v1.0.0`.
4. Attach the APK file to the release; do not commit it to the repository.
5. Add concise notes describing verified changes and compatibility.

The supplied file is named `app-debug.apk`, suggesting it is a debug build. Have the project maintainer verify that it is appropriate for public distribution before publishing it as a production release.
