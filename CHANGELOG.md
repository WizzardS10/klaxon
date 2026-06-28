# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.0] - 2026-06-28

### Added
- Gradle-based build system replacing legacy Ant build
- GitHub Actions workflow for automated APK builds and testing
- ProGuard code obfuscation for release builds
- Kotlin DSL build configuration (build.gradle.kts)
- Support for modern Android devices (API 21-34)
- Runtime permission handling for POST_NOTIFICATIONS (Android 13+)
- Automated testing pipeline with JUnit and Espresso
- Comprehensive README with build instructions
- `proguard-rules.pro` for production release optimization
- `settings.gradle.kts` for modern Gradle configuration

### Changed
- Migrated from Eclipse-era project structure to modern Android Studio layout
- Updated target SDK from 4 to 34
- Updated minimum SDK from 4 to 21
- Updated version code to 30
- Enhanced AndroidManifest.xml with explicit `android:exported` attributes for compliance
- Improved ProGuard rules for better code obfuscation and release optimization
- Dependency management now uses Maven Central and Google Maven repositories
- Updated to current Gradle best practices

### Deprecated
- Legacy build.xml and Ant-based build system
- Support for Android API levels below 21

### Fixed
- Updated manifest to comply with Android 12+ requirements for receiver exports
- Added missing notification permission declaration for modern Android versions
- Fixed deprecated multiprocess provider attribute

### Security
- Added ProGuard obfuscation for production releases
- Updated build security with current Gradle best practices
- Configured code shrinking and optimization for release builds

### Technical Details
- Java 11 source/target compatibility
- Gradle caching for faster builds
- Transitioned from legacy Android Build Tools to modern Gradle Plugin for Android

### Breaking Changes
- Minimum API level increased from 4 to 21. Devices running Android 4.x-5.0 will no longer be supported.

## [0.27] - Original Release

### Features (Original Implementation)
- SMS/MMS page receiving and notifications
- Canned reply system for on-call responses
- SMS sending capabilities
- Preferences and configuration management
- Page history viewing
