# Angry Birds Space HD display stretch patch

This repository's Actions workflow patches the existing APK without rebuilding or
replacing libtouchHLE.so. It adds --no-preserve-aspect-ratio only for
com.rovio.AngryBirdsSpaceHD, retaining the current landscape-left and rotation flags.

Place the original Android APK at the repository root as input.apk and push it.
The workflow will produce a signed APK as a downloadable Actions artifact.
