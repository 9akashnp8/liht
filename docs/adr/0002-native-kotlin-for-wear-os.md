# Native Kotlin on phone and watch

The user logs on an Android phone and a Galaxy Watch (Wear OS). The app is native Kotlin, using Jetpack Compose on the phone and Compose for Wear OS on the watch, with the domain model in a Kotlin module shared by both. This commits Liht to Android only.

## Considered Options

- **PWA**: can't run on Wear OS.
- **Flutter / React Native**: Wear OS support is weak or unofficial, and the watch still needs native code for the Wear Data Layer and Health Services.
