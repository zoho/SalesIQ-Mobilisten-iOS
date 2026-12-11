[![Platform](https://img.shields.io/badge/platforms-iOS-orange.svg)](https://github.com/zoho/SalesIQ-Mobilisten-iOS-SP)
[![SupportedLanguages](https://img.shields.io/badge/languages-Swift%20%7C%20%20ObjectiveC-green.svg)](https://www.zoho.com/salesiq/help/developer-guides/mobilisten/ios/intro)
[![Version](https://img.shields.io/badge/version-11.1.0-blue.svg)](https://cocoapods.org/pods/Mobilisten)

# SalesIQ Mobilisten iOS SDK

Connect with customers at every step of their journey. Deliver the best in-app experience with Mobilisten’s live chat and voice call support. Mobilisten makes it easy for customers to reach you from any screen within your app, get their questions answered instantly, and make confident, informed decisions.

> [!WARNING]
> **CocoaPods support is deprecated.** We no longer publish new versions of the `Mobilisten` and `MobilistenCalls` pods to the CocoaPods trunk, which became [read-only](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) on 2 December 2026. The last version available on CocoaPods is **11.1.0**.
>
> Starting with **11.2.0**, Mobilisten is distributed through **Swift Package Manager** and as downloadable frameworks from the [SalesIQ-Mobilisten-iOS-SP](https://github.com/zoho/SalesIQ-Mobilisten-iOS-SP) repository. Versions already published to CocoaPods will continue to install as normal.

## Installation using Swift Package Manager (recommended)

Add `https://github.com/zoho/SalesIQ-Mobilisten-iOS-SP` as a package dependency in Xcode and choose the products your targets need: `Mobilisten`, `MobilistenCalls`, `MobilistenNotification` and `MobilistenNotificationContent`.

See the [SalesIQ-Mobilisten-iOS-SP README](https://github.com/zoho/SalesIQ-Mobilisten-iOS-SP#readme) for step-by-step instructions, the target mapping for each product, and manual framework installation.

## Installation using CocoaPods (deprecated)

Existing CocoaPods integrations continue to work up to version 11.1.0. Here is an example Podfile where Mobilisten is included.

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '15.0'

target 'Project Target' do
  use_frameworks!
  pod 'Mobilisten', '11.1.0'
  # Only if using audio call support
  pod 'MobilistenCalls', '1.3.5'
end
```

> Note: When using "pod MobilistenCalls", it is mandatory to add "pod Mobilisten".

After **Mobilisten** is added to your Podfile, run the `pod install` command to complete the installation.

> From Mobilisten iOS SDK **v10.3.0**, we officially support **Mac Catalyst**.

## Getting Started

Mobilisten comes with a set of highly configurable APIs to suit your needs. Register your app's Bundle ID via the SalesIQ Console to generate the `App` and `Access` keys for Mobilisten.

## Initializing Mobilisten
Use the `ZohoSalesIQ.initWithAppKey(:accessKey:completion:)` API to initialize Mobilisten.
```swift
import Mobilisten
import MobilistenCalls // Only if using audio call support

// Initialize MobilistenCalls (only if you're using it)
ZohoSalesIQCalls.initialise()

// Initialize Mobilisten SDK
ZohoSalesIQ.initWithAppKey("YOUR_APP_KEY", accessKey: "YOUR_ACCESS_KEY") { error in
    if error == nil {
        print("Mobilisten initialized successfully.")
    } else {
        print("Initialization failed: \(error?.message)")
    }
}
```

## Documentation

The full developer guide, including installation, push notifications, and the complete API reference, is available at
[https://www.zoho.com/salesiq/help/developer-guides/mobilisten/ios/intro](https://www.zoho.com/salesiq/help/developer-guides/mobilisten/ios/intro).
