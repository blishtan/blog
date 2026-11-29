+++
title = "Now What? Sharing Your First iOS Build"
description = "TestFlight internal, TestFlight external or Firebase ad hoc: the ways to get an iOS build to people, and when each one fits."
type = ["posts","post"]
tags = [
    "ios",
    "testflight",
    "firebase",
    "distribution",
    "provisioning",
]
date = "2026-11-29"
draft = true
cover = "/sharing-your-first-ios-build.png"
categories = [
    "Development",
    "iOS",
]
[ author ]
  name = "Blishtan"
+++

![A hand slipping an orange card into a phone](/sharing-your-first-ios-build.png)

You've got your first build and you want to share it with somebody, but you don't know how. There are a few ways to do it. Each has its pros and cons, and each suits a different situation.

---

## TestFlight

TestFlight is Apple's own platform for distributing builds. You never send anyone an `.ipa` here: you upload the build to App Store Connect and Apple delivers it to your testers. You can share a build within your team through **internal testing**, or with the rest of the world through **external testing**. Both can be split further into testing groups, for example "QA", "Stakeholders" or "Dev team".

### Internal testing

As the name suggests, internal testing is for your own team. That means people who are in your Apple developer team and have an App Store Connect account. Apple lets five roles be internal testers: Account Holder, Admin, App Manager, Developer and Marketing.

Testers have to be added to your developer team and accept the TestFlight invitation. After that, distribution is easy: add a new build to the internal group you pick, and voilà, everyone in it gets an email about the new build with your testing notes.

**Pros**
- Easy to distribute
- No review: a build is available to testers as soon as App Store Connect finishes processing it
- Fast iteration

**Cons**
- You can only invite people who are already in your Apple developer team
- Only 100 tester slots per app

### External (beta) testing

External testing is great when you want to share the app with a wider audience. You can invite external testers through two channels.

**Email.** You invite the people who might be interested directly, either one by one or by importing a CSV file with your testers' names and emails.

**Public link.** This is the easy way to reach people who want to try your app, especially when you don't know them in advance. It works best for community testing: post the link in community channels, or share it inside your client's organization so anyone there can test.

**Pros**
- No extra overhead. No UDIDs, no adding testers to your development team. Just share the link or send the email invitations.
- 10,000 tester slots

**Cons**
- Beta App Review. The first build of each version goes through review (later builds may not need a full one), and you have to give Apple a working test setup: if the app has a login, provide credentials; if it has a backend, make sure it's ready for testing; and so on. A rejection can push back your testing schedule.
- Slower in general

---

## Firebase App Distribution (ad hoc)

This is the best option if you have a cross-platform team (React Native, Flutter, …), or if you have an app for each platform and want to distribute both through one shared platform. In my view, it's also the option with the most overhead.

Because you're not distributing through Apple's platform, there are a few boxes to check first.

### Device registration

Each device's UDID (Unique Device Identifier) has to be registered with Apple. Registering a device allows it to install ad hoc and development builds. For the first 10 devices, registration is immediate. Past that limit, it can take 24–72 hours, which Apple calls device processing. The annual limit is 100 devices per product family per membership year, so your team can register up to 100 iPhones and 100 iPads.

### Distribution certificate

Apple issues this certificate, and it identifies your developer team as the one that signed a distribution build. This is the second piece of the puzzle.

### Provisioning profile

This is an Apple-signed file embedded in your development or ad hoc build. It tells iOS which app it covers, which signing certificates are allowed, which devices can run the app, which entitlements the app can use, and when the authorization expires.

Once all your devices are processed and the distribution certificate exists, you can create the provisioning profile. That profile then gets embedded in your ad hoc build.

The catch is that the device list is baked into the profile. Every time you add a new device, you have to regenerate the profile and rebuild (or re-sign) the app before that device can install it. This is the overhead you'll feel most: a new tester means a new build.

### Installing the build

Once the build is uploaded to Firebase, testers get an email invitation. They accept it on their iPhone and install the app through Firebase App Tester, a web clip that sits on their home screen and lists the available builds.

Firebase also helps with the UDID hunt. When testers accept the invitation, they can register their device, and Firebase collects the UDIDs for you to export. You still have to register those devices with Apple and update the profile yourself, but at least you don't have to chase people for their identifiers.

---

## Just send the .ipa?

Why not send clients the `.ipa` and let them install it directly? With an ad hoc build you technically can, just not by tapping on the file. Someone has to connect the iPhone to a Mac and install the build with Apple Configurator or Xcode's Devices and Simulators window.

That's definitely not how you want to distribute your app every time you make a new build.

---

So which way suits you and your needs? If you're still not sure, [send me an email](mailto:martin@blishtan.com) and we'll figure it out together.

---

## Sources

- [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/), App Store Connect Help
- [Invite internal testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/), App Store Connect Help
- [Invite external testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/), App Store Connect Help
- [Register a single device](https://developer.apple.com/help/account/devices/register-a-single-device/), Apple Developer Account Help
- [Create a certificate signing request](https://developer.apple.com/help/account/certificates/create-a-certificate-signing-request/) and [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview/), Apple Developer Account Help
- [Create an ad hoc provisioning profile](https://developer.apple.com/help/account/provisioning-profiles/create-an-ad-hoc-provisioning-profile/), Apple Developer Account Help
- [Distribute iOS apps to testers](https://firebase.google.com/docs/app-distribution/ios/distribute-console), Firebase App Distribution docs
