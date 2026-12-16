# Peach Spatial

A small visual experience for PICO Spatial: a stylized three-dimensional peach,
a green leaf, and a floating native-text label in a spatial volume.

This repository is the Android Gradle export of the Unity 6000.3.25f1 project.
It includes the prebuilt Unity native libraries and runtime scene assets needed
to build the application without a local Unity Editor. The export uses the PICO
Spatial Adapter backend.

## Build

Use an Android SDK with the platform requested by `launcher/build.gradle`,
a compatible JDK, and Gradle 9.3.1. Set `ANDROID_HOME` and `JAVA_HOME`, then run:

```sh
gradle --no-daemon :launcher:assembleRelease
```

The APK is written beneath `launcher/build/outputs/apk/release/`.
The reproducible demo build uses Android's default debug signing identity with
the release variant; the packaged application is not debuggable. Do not use
this signing identity for applications that require a private production key.

The verified V1.0.0 APK is distributed through this repository's Releases page.
The app package is `com.peachspatial.app`. A compatible PICO Spatial runtime is
required; a conventional Android phone is not a supported display target.

## Publication

`vibelab.yaml` contains the VibeLab listing configuration. Runtime screenshots
and local publishing state are upload inputs and are not tracked in Git.
The initial VibeLab handoff is a draft; it does not establish review approval
or public availability in the VibeLab catalogue.

The peach geometry, texture, label composition, and launcher artwork were
created for this demo. Third-party runtime binaries and libraries remain
subject to their respective licenses; this repository does not relicense them.
