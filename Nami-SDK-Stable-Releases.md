# v3.3.0-1 (Jul 10, 2025)

## Updates Native Dependencies

- Apple SDK v3.3.0.2- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#3302-jul-10-2025)
- Android SDK v3.3.0.1- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3301-jul-10-2025)

# v3.3.0 (Jul 9, 2025)

## New Features
- Support for Nami Flow experiences
- Support for the React Native New Architecture

## Breaking Changes

- `Nami.configure` configuration object now accepts a single `appPlatformID` instead of the old way which broke out a separate `appPlatformID-apple` and `appPlatformID-android` 
- Android minimum versions update: Target & Compile SDK 35, Kotlin 1.9.20, Gradle 8.6.21, Core Library Desugaring 2.0.4

## Enhancements
- Modernize sample app projects

## Updates Native Dependencies

- Apple SDK v3.3.0.1- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#3301-jul-9-2025)
- Android SDK v3.3.0- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#330-jul-9-2025)


# v3.2.11 (May 23, 2025)

## Updated Native SDK Dependencies

- Apple SDK v3.2.11- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#3211-may-22-2025)
- Android SDK v3.2.11- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3211-may-22-2025)

# v3.2.10 (Apr 30, 2025)

## Updated Native SDK Dependencies

- Apple SDK v3.2.10- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#3210-apr-30-2025)
- Android SDK v3.2.10- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3210-apr-30-2025)

# v3.2.9 (Jan 31, 2025)

## Updated Native SDK Dependencies

- Apple SDK v3.2.9- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#329-jan-13-2025)
- Android SDK v3.2.9- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#329-jan-30-2025)

# v3.2.8 (Nov 7, 2024)

## Updated Native SDK Dependencies

- Apple SDK v3.2.8- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#328-nov-7-2024)
- Android SDK v3.2.8- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#328-nov-7-2024)

# v3.2.7 (Oct 27, 2024)

## Updated Native SDK Dependencies

- Apple SDK v3.2.7- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#327-oct-27-2024)
- Android SDK v3.2.7- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#327-oct-27-2024)

# v3.2.6 (Oct 10, 2024)

## Updated Native SDK Dependencies

- Android SDK v3.2.6- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#326-oct-10-2024)

# v3.2.5 (Oct 9, 2024)

## Updated Native SDK Dependencies

- Apple SDK v3.2.6- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#326-oct-9-2024)
- Android SDK v3.2.5- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#325-oct-9-2024)

# v3.2.4 (Sep 26, 2024)

## Bugfixes
- Amazon FireTV: Honor `allowOffers` flag in `NamiPaywallManager.setProductsDetails`

## Updated Native SDK Dependencies

- Apple SDK v3.2.4- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#324-sep-26-2024)
- Android SDK v3.2.4- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#324-sep-26-2024)

# v3.2.3-2 (Aug 30, 2024)

## Maintenance
- Bump `targetSdkVersion` to `34` for bridge and sample apps

## Updated Native SDK Dependencies

- Android SDK v3.2.3.1- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3231-aug-30-2024)

# v3.2.2-5 (Aug 24, 2024)

## Updated Native SDK Dependencies
- Android SDK v3.2.2.2

# v3.2.2-4 (Aug 21, 2024)

# Bugfix
- resolve issue preventing `NamiSKU` being sent in `NamiPaywallEvent`

# v3.2.2-3 (Aug 14, 2024)

## Updated Native SDK Dependencies
- Android SDK v3.2.2.1

# v3.2.2-2 (Aug 8, 2024)

Fix issue with passing `PaywallLaunchContext` `customObject` from RN bridge to Android native layer.

# v3.2.2 (Aug 8, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.2.2- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#322-aug-7-2024)
- Android SDK v3.2.2- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#322-aug-8-2024)

# v3.2.1 (Jul 24, 2024)

## Breaking Changes

- Android: Bumped Android compile sdk to 34
- Android: Bumped Kotlin dependency to 1.8.20

## Enhancements
- Add additional `NamiPaywallEvent` collapse drawer and video events

## Updated Native SDK Dependencies
- Apple SDK v3.2.1- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#321-jul-24-2024)
- Android SDK v3.2.1- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#321-jul-24-2024)


# v3.2.0 (Jul 10, 2024)

## Enhancements
- Update `Nami.configure` to promise-based instead of callback
- The optional `NamiPaywallActionHandler` from `NamiCampaignManager.launch` now returns a single `NamiPaywallEvent` instead of a long list of individual values
- Added `NamiPaywallManager.setAppSuppliedVideoDetails` (advanced use case)
- Added `customObject` to `PaywallLaunchContext` definition (advanced use case)

## Updated Native SDK Dependencies
- Apple SDK v3.2.0- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#320-jun-5-2024)
- Android SDK v3.2.0- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#320-jun-5-2024)

# v3.1.34 (Mar 24, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.34- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#3134-mar-26-2024)

# v3.1.32 (Mar 1, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.32- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3132-feb-28-2024)
- Android SDK v3.1.32- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3132-feb-28-2024)

# v3.1.31 (Feb 19, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.31- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3131-feb-19-2024)
- Android SDK v3.1.31- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3131-feb-19-2024)

# v3.1.30 (Feb 5, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.30- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3130-feb-05-2024)
- Android SDK v3.1.30- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3130-feb-05-2024)

# v3.1.28 (Jan 12, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.28- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3128-jan-12-2024)

## Unchanged Native SDK Dependencies
- Android SDK v3.1.24- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3124-jan-9-2024)

# v3.1.27 (Jan 9, 2024)

## Updated Native SDK Dependencies
- Android SDK v3.1.24- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3124-jan-9-2024)
- Apple SDK v3.1.27- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3127-jan-9-2024)

# v3.1.26 (Jan 3, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.26- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3126-jan-3-2024)

## Unchanged Native SDK Dependencies
- Android SDK v3.1.23- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3123-dec-28-2023)

# v3.1.24 (Jan 2, 2024)

## Updated Native SDK Dependencies
- Apple SDK v3.1.24- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3124-jan-2-2024)

## Unchanged Native SDK Dependencies
- Android SDK v3.1.23- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3123-dec-28-2023)

# v3.1.23 (Dec 28, 2023)

## Enhancement
- Android: use improved version of `NamiPaywallManager.buySkuCancel` from RN bridge

Update to Apple and Android native dependency.

## Updated Native SDK Dependencies
- Apple SDK v3.1.23- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3123-dec-28-2023)
- Android SDK v3.1.23- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3123-dec-28-2023)

# v3.1.22 (Dec 28, 2023)

Update to Apple and Android native dependency.

## Updated Native SDK Dependencies
- Apple SDK v3.1.22- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3122-dec-20-2023)
- Android SDK v3.1.22- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3122-dec-26-2023)

# v3.1.21 (Dec 6, 2023)

Update to Apple and Android native dependency.

## Updated Native SDK Dependencies
- Apple SDK v3.1.21- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3121-dec-5-2023)
- Android SDK v3.1.21- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3121-dec-5-2023)

# v3.1.20 (Nov 16, 2023)

Update to Apple and Android native dependency.

## Updated Native SDK Dependencies
- Apple SDK v3.1.20- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3120-nov-16-2023)
- Android SDK v3.1.20- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3120-nov-16-2023)

# v3.1.19 (Nov 13, 2023)

Update to Apple and Android native dependency.

## Maintainance
- Add optional `namiCommands` to type definition for `NamiConfiguration`

## Updated Native SDK Dependencies
- Apple SDK v3.1.19- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3119-nov-13-2023)
- Android SDK v3.1.19- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3119-nov-13-2023)

# v3.1.18 (Nov 8, 2023)

Update to Apple native dependency.

## Updated Native SDK Dependencies
- Apple SDK v3.1.18- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3118-nov-1-2023)

# v3.1.17 (Nov 1, 2023)

Jumping version forward to 3.1.17 to align with native dependencies.

## Enhancements
- Simply NamiPurchaseSuccess objects to require fewer features in order to call `NamiPaywallManager.buySkuComplete`

## Updated Native SDK Dependencies
- Apple SDK v3.1.17- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3117-nov-1-2023)
- Android SDK v3.1.17- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3117-nov-1-2023)

# v3.1.14 (Oct 26, 2023)

## Bugfix
- Resolves issue with eligibility detection when product groups are passed into `NamiCampaignManager.launch`

## Updated Native SDK Dependencies
- Apple SDK v3.1.15- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3115-oct-23-2023)

# v3.1.13 (Oct 18, 2023)

## Enhancement
- Pass null `promoId` instead of an empty string when not set.

## Updated Native SDK Dependencies
- Apple SDK v3.1.14- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3114-oct-6-2023)
- Android SDK v3.1.16- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3116-oct-11-2023)

# v3.1.12 (Sep 28, 2023)

Apple dependency bump resolves an edge case where a background listener could start listening, and making API requests, even if the SDK isn't in a fully configured state, but has some fully configured artifacts in cache from prior runs of the app install.

Android dependency bump resolves an issue on FireTV where Nami's listeners would process a purchase event when not intended, such as when a customer is using Nami paywalls on top of their own subscription/IAP code.

## Updated Native SDK Dependencies
- Apple SDK v3.1.13- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3113-sep-28-2023)
- Android SDK v3.1.14- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3114-sep-28-2023)

# v3.1.11 (Sep 27, 2023)

This is a stability focused release containing a number of improvements and safe guards to avoid crashes or incorrect state.

## Notable Changes
- Apple: Don't allow the SDK to be configured multiple times within the same app initialization
- Android: Guard against potential crashes if certain methods were invoked before the SDK was configured

## Updated Native SDK Dependencies
- Apple SDK v3.1.12- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3112-sep-26-2023)
- Android SDK v3.1.13- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3113-sep-26-2023)

# v3.1.10 (Sep 20, 2023)

## Notable Changes
- Closer alignment of Nami RN SDK versioning with native Nami SDK dependencies
- Android: Remove a proguard rules addition that lead to a crash
- Android: Bump `targetSdk` and `compileSdk` to 33
- Apple: Resolve an issue with `NamiCampaignManager.isCampaignAvailable` could return true, even when underlying paywall data was unavailable, resulting in a failed `NamiCampaignManager.launch`

## Updated Native SDK Dependencies
- Apple SDK v3.1.10- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3110-sep-20-2023)
- Android SDK v3.1.10- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3110-sep-20-2023)

# v3.0.34 (Sep 15, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.1.9- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v319-sep-14-2023)
- Android SDK v3.1.9- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v319-sep-13-2023)

# v3.0.33 (Sep 13, 2023)

## Bugfixes
- Resolve text truncation issue on iOS 17/tvOS 17

## Updated Native SDK Dependencies
- Apple SDK v3.1.8- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v318-sep-13-2023)

# v3.0.32 (Sep 12, 2023)

## Bugfixes
- Android: resolve crash in `NamiPaywallManager.buySkuComplete`
- Fix missing type definition for `NamiPaywallManager.buySkuCancel`

## Updated Native SDK Dependencies
- Android SDK v3.1.8- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v318-sep-12-2023)

# v3.0.31 (Sep 6, 2023)

## New Features
- Add `NamiPaywallManager.registerDeeplinkActionHandler` to receive callbacks and implement desired logic when a paywall button is tied to a deeplink action.

## Enhancements
- Emit `PURCHASE_PENDING` event during paywall launch lifecycle when the purchase process is initiated 

## Updated Native SDK Dependencies
- Android SDK v3.1.7- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v317-sep-7-2023)
- Apple SDK v3.1.7- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v317-sep-6-2023)

# v3.0.30 (Aug 29, 2023)

## New Features
- iOS, tvOS 17 compatibility

## Enhancements
- For paywall-only customers: added `NamiPaywallManager.buySkuCancel` to trigger notify the Nami SDK when the user has canceled out of the App Store purchase flow. Nami clears any the progress indicators on paywall product buttons when `NamiPaywallManager.buySkuComplete` or `NamiPaywallManager.buySkuCancel` is received.
- For Nami subscription management customers: `NamiEntitlementManager.clearProvisionalEntitlementGrants` to clear out provisional entitlement grants. Useful for purchase testing scenarios.

## Chore
- Update how the Android side of the RN SDK pulls in dependencies to facilitate pulling in the Android SDK or Amazon SDK based upon product flavors. You will need to add a `implementation` line for the Nami SDK to your `app/build.gradle` See this example: 
- Updated `TestNamiTV` sample app to reflect the above difference

## Updated Native SDK Dependencies
- Android SDK v3.1.5- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v315-aug-29-2023)
- Apple SDK v3.1.6- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v316-aug-29-2023)

# v3.0.29 (Aug 15, 2023)

## Updated Native SDK Dependencies
- Android SDK v3.1.3- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v313-aug-23-2023)
- Apple SDK v3.1.4- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v314-aug-23-2023)

# v3.0.28 (Aug 15, 2023)

## Updated Native SDK Dependencies
- Android SDK v3.1.2- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v312-aug-15-2023)
- Apple SDK v3.1.3- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v313-aug-15-2023)

# v3.0.27 (Aug 4, 2023)

## Bugfix
- Fix typescript error in `NamiEntitlementManager`

## Updated Native SDK Dependencies
- Android SDK v3.1.1- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v311-aug-3-2023)

# v3.0.26 (Aug 2, 2023)

## Bugfix
- Apple: Fix sku id reference in paywallActionHandler callback
- Update subscription removers to be aligned for right usage.

## Maintenance
- Adjust bridge code to use typescript

# v3.0.25 (Jul 27, 2023)

## Updated Native SDK Dependencies
- Android SDK v3.1.0- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v310-jul-27-2023)
- Apple SDK v3.1.2- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v312-jul-27-2023)

# v3.0.24 (Jul 26, 2023)

## Breaking Changes
- Adjust `actionCallback` order:
--  action, campaignId, paywallId, campaignName, campaignType, **campaignLabel**, campaignUrl, paywallName, segmentId, externalSegmentId, deeplinkUrl, skuId, **componentChangeId**, **componentChangeName**, purchaseError, purchases,

## Enhancements
- Apple: update native dependency to 3.1.1
- Add `TOGGLE_CHANGE`, `PAGE_CHANGE`, `SLIDE_CHANGE` action types
- NamiSKU: add `promoId` and `promoToken` fields

## Chore
- Android: adjust bridge to be ready for Android 3.1.x with similar functionality
- Update TV sample app to use different product flavors or Amazon and Android versions of native SDKs
- Update sample app to adapt to the above changes

# v3.0.23 (Jul 20, 2023)

## Enhancement
- Added `NamiPaywallManager.registerRestoreHandler` 

# v3.0.22 (Jul 19, 2023)

## Bugfix
- Android: If a `productsGroup` key was not passed into `PaywallLaunchContext` supplied to `NamiCampaignManager.launch` and empty product group list was incorrectly sent to native layer, resulting in no products shown on supporting paywall templates.
- Apple: Run `NamiPaywallManager.isHidden` check on main thread as it pertains to a view

## Chore
- Amazon/FireTV: Amazon Appstore support is now in a native SDK build flavor published to Nami's Amazon maven location

## Updated Native SDK Dependencies
- Android SDK v3.0.24- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3024-jul-19-2023)

# v3.0.21 (Jul 18, 2023)

## Enhancements
- Apple: Add `NamiPaywallManager.isHidden` for advanced use case where Nami Window is in use.
- Apple: Improve focus handling on tvOS with certain paywall templates

## Updated Native SDK Dependencies
- Apple SDK v3.0.25- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3024-jul-18-2023)

# v3.0.20 (Jul 17, 2023)

## Enhancements
- Android: Improve API interactions on first run
- Android: Improve focus state handling on Android TV/ Fire TV
- Android: Modify behavior of paywall restore action to do be better aligned for TV form factor and plan type

## Bugfixes
- Apple: Fix thread data race which could result in a bad access crash
- Apple: Fix issue in `NamiPaywallManager.registerBuySkuHandler` where the `NamiSKU` `id` field could be incorrect

## Updated Native SDK Dependencies
- Apple SDK v3.0.24- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3024-jul-17-2023)
- Android SDK v3.0.23- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3023-jul-17-2023)

# v3.0.19 (Jul 12, 2023)

## Breaking Changes
- `NamiCampaignManager.launch` action callback now emits in the following order:
    - action, campaignId, paywallId, campaignName, campaignType, campaignLabel, campaignUrl, paywallName, segmentId, externalSegmentId,  deeplinkUrl, skuId, purchaseError, purchases

## Bugfixes
- Fixes type reference on `NamiPaywallManager.hide`
- Fixes parameter order on paywall action callback

# v3.0.18 (Jul 11, 2023)

## Breaking Changes
- Add `url` parameter in second position to `NamiCampaignManager.launch`.
- Removed callbacks on `NamiCustomerManager.login`, which were Apple-only, in lieu of `NamiCustomerManager.registerAccountStateHandler` which works on all platforms

## New Features
- Support for deeplink campaigns
- Add `NamiPaywallManager.registerSignInHandler` to receive callbacks from a paywall's sign-in control
- Support for Nami window and supporting functions (controlled access)

## Bugfixes
- Fixes crashing bug on Android side when `NamiCustomerManager.isLoggedIn` is called too early in the lifecycle

## Internal Improvements via Updated Native SDK Dependencies
- Apple SDK v3.0.23- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3023-jul-11-2023)
- Android SDK v3.0.22- [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3022-jul-11-2023)

# v3.0.17 (Jun 29, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.0.20- [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3020-jun-29-2023)

# v3.0.16 (Jun 29, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.0.19 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3019-jun-29-2023)
- Android SDK v3.0.19 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3019-jun-29-2023)

# v3.0.15 (Jun 27, 2023)

## New Feature
- Support anonymous mode (advanced use case): `NamiCustomerManager.setAnonymousMode`, `NamiCustomerManager.inAnonymousMode`

## Enhancements
- Pass additional metadata through `paywallActionHandler`

## Bugfixes
- Fix type issues with `PaywallLaunchContext`

## Updated Native SDK Dependencies
- Apple SDK v3.0.18 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3018-jun-27-2023)
- Android SDK v3.0.18 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v3018-jun-27-2023)

# v3.0.14 (Jun 16, 2023)

## Enhancements
- Add support for passing `PaywallLaunchContext` into `NamiCampaignManager.launch`

## Updated Native SDK Dependencies
- Apple SDK v3.0.16 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3016-june-16-2023)

# v3.0.13 (Jun 13, 2023)

## Enhancements
- Support loading initial config file used by the SDK to bootstrap the first run

## Updated Native SDK Dependencies
- Apple SDK v3.0.15 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3015-june-12-2023)
- Android SDK v3.0.16 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3016-jun-13-2023)

# v3.0.12 (Jun 8, 2023)

## Enhancements
- Update Android side of SDK and TestNamiTV sample app to minSdkVersion 22

# v3.0.11 (Jun 7, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.0.14 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3014-may-31-2023)
- Android SDK v3.0.13 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3013-jun-7-2023)

# v3.0.10 (May 30, 2023)

## Bug Fixes
- Fixed crash in Apple bridge `NamiCustomerManager.registerAccountStateHandler`
- Fixed console warnings related to `NativeEventEmitters`

## Enhancements
- Added TestNamiTV sample app utilizing `react-native-tvos` 

## Updated Native SDK Dependencies
- Apple SDK v3.0.13 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v3013-may-30-2023)
- Android SDK v3.0.11 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#3010-may-25-2023)

# v3.0.9 (May 15, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.0.9 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v309-may-10-2023)
- Android SDK v3.0.9 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#309-may-10-2023)


# v3.0.8 (May 11, 2023)

## Updated Native SDK Dependencies
- Apple SDK v3.0.8 - [Release Notes](https://github.com/namiml/nami-apple/wiki/Nami-SDK-Stable-Releases#v308-may-8-2023)
- Android SDK v3.0.8 - [Release Notes](https://github.com/namiml/nami-android/wiki/Nami-SDK-Stable-Releases#v308-april-11-2023)





