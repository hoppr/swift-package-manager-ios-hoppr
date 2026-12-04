# Hoppr SDK for iOS and tvOS

Swift Package of the Hoppr SDK 2.0.10-dev (iOS 16+, tvOS 16+).

## Installation

In Xcode: File > Add Package Dependencies, enter
`https://github.com/hoppr/swift-package-manager-ios-hoppr.git` and pick version 2.0.10-dev.

Or in `Package.swift`:

```swift
.package(url: "https://github.com/hoppr/swift-package-manager-ios-hoppr.git", from: "2.0.10-dev")
```

## Usage

```swift
import SwiftUI
import HopprSDK

@main
struct MyApp: App {
    init() {
        Hoppr.shared.initialize(appKey: "<app key>", userId: "user-id")
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .hopprScreen("Home")
        }
    }
}

Hoppr.shared.trigger("ON_ELEMENT_CLICKED", params: ["BUTTON_ID": "play"])
let result = await Hoppr.shared.loadAdvert("Video")
```
