# SideLand CI

Bitrise runs the `testflight` workflow from here. The Xcode project itself is exported from Unity
(Sideworks > Build > iOS Xcode Project), zipped and served from the game VPS; the workflow downloads it
(`BUILD_URL`), signs it with Xcode automatic signing through the workspace's App Store Connect API key and
uploads it to TestFlight.
