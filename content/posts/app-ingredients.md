+++
title = "App Ingredients"
description = "What is inside an iOS .app bundle and the .ipa that carries it: the executable, Info.plist, signing, assets, frameworks, Payload, SwiftSupport and Symbols."
type = ["posts","post"]
tags = [
    "ios",
    "xcode",
    "distribution",
    "code_signing",
    "ipa",
]
date = "2026-12-19"
draft = false
cover = "/app-ingredients.png"
images = ["/app-ingredients.png"]
categories = [
    "Development",
    "iOS",
]
[ author ]
  name = "Blishtan"
+++

<img src="/app-ingredients.png" alt="An onion, half orange and half white, outlined in black" width="1672" height="941" style="height: auto;">

The code looks nice, all tests are passing and now you want to [distribute the app](/posts/sharing-your-first-ios-build/). But what is the app?

---

## The .app

It is a bundle - it acts as a file. In a nutshell it is a folder that contains the executable, assets, signing and some metadata. When you have the app, you can run it on a device.

How can I make one? It's quite easy. Open Xcode and click Run, or run `xcodebuild` from the command line:

```bash
xcodebuild -scheme MyApp -configuration Release -destination 'generic/platform=iOS' build
```

The app is signed for your own device and you can't easily share your .app with other people.

If you want to explore the contents of the .app, open Xcode and click `Product → Show Build Folder in Finder`. Right-click the .app and choose `Show Package Contents` to look inside.

<img src="/app.png" alt="A folder labeled .app holding App, Info.plist, CodeResources, embedded.mobileprovision, Assets.car, AppIcon.png, *.lproj, Frameworks and Config files" width="1672" height="941" style="height: auto;">

### Contents

**App executable**\
Compiled Swift and Objective-C code and statically linked libraries. It is the binary that iOS launches, named after your app.

**Info.plist**\
Holds the bundle ID, version and build number, display name, minimum iOS version, and the texts shown in permission prompts, such as camera or location access.

**CodeResources**\
A list of hashes, one for every file in the bundle. If any file changes after signing, the hashes stop matching and iOS refuses to launch the app.

**embedded.mobileprovision**\
The provisioning profile: information about who signed the app, which devices it can run on and which capabilities it may use.

**Assets.car**\
The compiled asset catalog: images, colors and app icons from `Assets.xcassets`.

**AppIcon PNGs**\
The app icons, copied out of the asset catalog as plain files so the system can show them on the Home Screen.

**\*.lproj**\
Localizations, containing translated strings and localized resources.

**Frameworks**\
Dynamic libraries and frameworks your app links.

**Config files**\
Files such as `GoogleService-Info.plist`, JSON, fonts or sounds. They're stored as plain files and are readable by anyone who unzips the .ipa.

---

## The .ipa

Apple came up with its own transport format: the .ipa. It adds almost nothing to the .app. Almost - Xcode re-signs  with a distribution certificate and profile (App Store, Ad Hoc or Enterprise).

You can imagine .ipa as a parcel box with a standardized format for distributing the app through Apple's channels (TestFlight, App Store) or third-party ad hoc distribution channels. Under the hood, it is just a zip archive.

How do you make one? Again, it is easy and you also have two options. Via Xcode: first you need to make an archive with `Product → Archive`, then export it in the `Organizer` window with `Distribute App`. Or from the command line:

```bash
xcodebuild archive -scheme MyApp -destination 'generic/platform=iOS' -archivePath build/MyApp.xcarchive
xcodebuild -exportArchive -archivePath build/MyApp.xcarchive -exportPath build -exportOptionsPlist ExportOptions.plist
```

<img src="/ipa.png" alt="A folder labeled .ipa holding Payload, SwiftSupport and Symbols folders" width="1672" height="941" style="height: auto;">

### Contents

**Payload**\
A folder with your app bundle. iOS and Apple's tools look for the app here, and the folder name is fixed.

**SwiftSupport**\
Copies of the Swift standard libraries for iOS versions that don't include the runtime themselves (before iOS 12.2). It's only added when your deployment target is old enough to need it, typically in App Store exports.

**Symbols**\
Included when you export with "Upload your app's symbols" enabled. App Store Connect uses it to symbolicate crash reports for you.

---

You know what the parcel box looks like and you know what the parcel holds - those are the ingredients of the app. In the next episode, I will tell you how to cook the app once, and then how to build your own **factory canteen**, one that cooks the app versions one after another.
