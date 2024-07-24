# Changelog

# v3.2.1-beta.2 (Jul 24, 2024)

## Breaking Changes

- Android: Bumped Android compile sdk to 34
- Android: Bumped Kotlin dependency to 1.8.20
## Enhancements
- Add additional `NamiPaywallEvent` collapse drawer and video events

## Updated Native SDK Dependencies
- Apple SDK v3.2.1- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#321-jul-24-2024)
- Android SDK v3.2.1- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#321-jul-24-2024)

# v3.2.0-beta.1 (May 16, 2024)

First release in the 3.2.x series. Major internal improvements to paywall support

## Enhancements
- Support for `NamiPaywallManager.setProductDetails` for advanced use cases where we don't have a direct connect to store APIs

## Native SDK Dependencies
- Android SDK v3.2.0-beta.01 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases)
- Apple SDK v3.2.0-beta.01 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases)

# v3.1.21-beta.5 (Dec 4, 2023)

## Native SDK Dependencies
- Android SDK v3.1.21-beta.03 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3121-beta03-dec-4-2023)

# v3.1.21-beta.4 (Dec 3, 2023)

## Native SDK Dependencies
- Apple SDK v3.1.21-beta.03 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3121-beta03-dec-3-2023)

# v3.1.21-beta.3 (Nov 28, 2023)

## Enhancements

- Support calling `Nami.config` multiple times for runtime reconfiguration 

## Bug Fixes

- Apple: Resolve issue with causing incorrect slides to show on Ventura
- Android: Fix incorrect styling in Ventura slide list 
- Android: Fix Ventura checkbox not clickable and legal text not appearing fully
- Android: Fix Ventura product button fitContent not working

## Native SDK Dependencies
- Android SDK v3.1.21-beta.02 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3121-beta02-nov-28-2023)
- Apple SDK v3.1.21-beta.02 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3121-beta02-nov-28-2023)


# v3.1.21-beta.2 (Nov 21, 2023)

## Enhancements
- Android: Improved support for Ventura paywall template

## Native SDK Dependencies
- Android SDK v3.1.21-beta.01 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3121-beta01-nov-19-2023)
- Apple SDK v3.1.21-beta.01 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3121-beta01-nov-19-2023)


# v3.1.21-beta.1 (Nov 19, 2023)

## Enhancements
- Apple: Improved support for Ventura paywall template

## Native SDK Dependencies
- Android SDK v3.1.20 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3120-nov-16-2023)
- Apple SDK v3.1.21-beta.01 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3120-beta01-nov-19-2023)

# v3.1.19-beta.1 (Nov 8, 2023)

## Maintainance
- Add optional `namiCommands` to type definition for `NamiConfiguration`

## Updated Native SDK Dependencies
- Android SDK v3.1.19-beta.01 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3119-beta01-nov-8-2023)
- Apple SDK v3.1.19-beta.01 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3119-beta01-nov-8-2023)

# v3.1.18-beta.1 (Nov 6, 2023)

## Updated Native SDK Dependencies
- Android SDK v3.1.18-beta.01 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3118-beta01-nov-6-2023)
- Apple SDK v3.1.18-beta.01 [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Early-Access-Releases#v3118-beta01-nov-6-2023)

# v3.0.35-beta.0 (Sep 19, 2023)

## Bug Fixes

- Android: Attempt to resolve Android 13 crash by moving to safer back button press methods
- Android: Remove a proguard addition that may be leading to another crash

## Updated Native SDK Dependencies
- Android SDK v3.1.10-beta.03 [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Early-Access-Releases#v3110-beta03-sep-19-2023)
