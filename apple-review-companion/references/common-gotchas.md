# Common Gotchas

Pre-production traps that will cost you a rejection round or a silently-broken feature. Every entry here came from a real production bug in a shipped app or a known iOS submission failure mode.

Last verified: 2026-10-24 (Guidelines "Last Updated: October 16, 2026"; TN3192 https://developer.apple.com/documentation/technotes/tn3192-migrating-your-app-from-the-deprecated-uirequiresfullscreen-key ; https://developer.apple.com/app-store/subscriptions/).

Organized by severity:
- **CRITICAL**: will cause silent feature loss for real users OR a rejection
- **HIGH**: will likely cause user-visible problems
- **MEDIUM**: quality-of-life or audit hygiene

## CRITICAL

### Widget extension deployment target defaults to current Xcode SDK

When you create a Widget Extension target in Xcode 16+, the template sets `IPHONEOS_DEPLOYMENT_TARGET` to whatever SDK Xcode is currently using (e.g. iOS 26.1). Your main app target is probably iOS 17.0. **Result:** `installd` on any device running iOS 17-26.0 silently filters out the widget extension during install with this log line:

```
installd: Ignoring app extension at .../YourWidget.appex because it doesn't work on this OS version
```

The app works fine. The user opens the widget gallery, types your app name, **finds nothing**. They assume there's no widget. Apple's reviewer testing on an older iPad will hit the same dead end.

**Fix:** edit `YourApp.xcodeproj/project.pbxproj` (or via Xcode → Target → Build Settings) and set the widget extension's `IPHONEOS_DEPLOYMENT_TARGET` to match the main app (e.g. `17.0`). Verify with `grep "IPHONEOS_DEPLOYMENT_TARGET" *.xcodeproj/project.pbxproj`: the value should match across targets unless you have a deliberate reason for divergence.

### App Group entitlement mismatch between main app and extension

If your widget extension needs to read the shared SwiftData container (or shared UserDefaults), the App Group identifier must match exactly between:
- Main app `.entitlements` → `com.apple.security.application-groups`
- Extension `.entitlements` → `com.apple.security.application-groups`
- Apple Developer Portal: both targets' provisioning profiles must include the App Group capability

A common typo: main app has `group.com.you.app` but the extension's entitlements file has `group.com.you.app.widget` (Xcode auto-suggests this). The extension can't read the shared container, the widget shows placeholder data, the user thinks the widget is broken.

**Fix:** the App Group identifier must be IDENTICAL across all targets that share data. Read all entitlements files in the project and verify.

### Build number not bumped across targets

`agvtool new-version -all <N>` bumps `CURRENT_PROJECT_VERSION` across every target in the project. Manual editing in Xcode usually misses the widget extension's build settings, and you ship with main app build=22 but widget=21. App Store Connect rejects the binary at upload with a confusing "build number mismatch" error.

**Fix:** always use `agvtool new-version -all 22` from the project root. Verify with `grep -c "CURRENT_PROJECT_VERSION = 22;" *.xcodeproj/project.pbxproj`: count should match the number of target configurations.

### Splash screen await blocking scene activation

Any `await` on the main actor during the first scene activation will freeze the launch screen. The reviewer hits a black screen for 5+ seconds and rejects under Guideline 2.1 App Completeness or 2.5 with crash-on-launch wording.

**Fix:** never call `await` from `application(_:didFinishLaunchingWithOptions:)` or `WindowGroup` body's initial render path. Push async work into `.task` modifiers or background `Task { ... }`. Test on a cold-launch sim with no debugger attached.

### Missing privacy strings for declared capabilities

If you declare `NSCameraUsageDescription` in `Info.plist` but actually use the camera, OR if you USE the camera but forgot the string, the app crashes the first time the API is invoked. Reviewers test every declared capability.

Common misses:
- Push notifications declared, but `aps-environment` missing from entitlements
- Local network used (Bonjour, mDNS), but `NSLocalNetworkUsageDescription` + `NSBonjourServices` missing
- Photos / camera roll write, but `NSPhotoLibraryAddUsageDescription` missing
- Microphone declared for sharing, but actually used → `NSMicrophoneUsageDescription` missing

**Fix:** grep your Info.plist for every `NS*UsageDescription`. For each, verify the corresponding API actually gets called somewhere in the codebase. Conversely, search for every API call to a permission-gated framework and verify the matching string is in Info.plist.

### iPhone-only apps are reviewed on iPad too (real Guideline 4 rejection, April 2026)

An iPhone-only app (`TARGETED_DEVICE_FAMILY = 1`) still runs on iPad in compatibility mode, and reviewers test it there (2.4.1). A real iPhone-only app was rejected under Guideline 4 (Design) on iPad Air 11" (M3), iPadOS 26.4: the iPadOS 26 floating Liquid Glass tab bar overlapped the bottom controls and the reviewer couldn't reach them. It had never been tested on iPad.

**You cannot detect iPad from an iPhone-only app.** In compatibility mode `userInterfaceIdiom` returns `.phone` and `horizontalSizeClass` returns `.compact`; every API reports iPhone values. Don't try.

**Fix:** make the layout robust: `.safeAreaInset(edge: .bottom, spacing: 0) { Color.clear.frame(height: 0) }` on the `TabView` (forces tab content above the floating bar), plus flexible spacing. Or go universal with a real iPad layout. Before every submit of an iPhone-only app, run it on an iPad simulator with the latest iPadOS.

### iPadOS 26 window resizing can't be opted out of

`UIRequiresFullScreen` is deprecated in iPadOS 26 (TN3192). Apps get Windowed Apps / Stage Manager resizing whether they want it or not. A narrow window gives compact width, i.e. your iPhone layout on an iPad, maybe with the tab bar in a different place than your regular-width code expects.

**Fix:** remove `UIRequiresFullScreen`, test at the minimum window size in both orientations, including sheets and the paywall.

### Paywall that can't close or can't load (2.1 risk)

At review time IAPs are often not attached or not yet propagated. A paywall with no close button, or with an infinite spinner while `Product.products(for:)` hangs, leaves the reviewer stuck = 2.1 rejection.

**Fix:** close button on every paywall presentation; wrap product loading in a timeout (~10 s) with a "Couldn't load purchase options" state and Retry; keep the free part of the app usable.

### Silent keep-alive audio running while nothing plays (2.5.4)

Apps with the `audio` background mode often keep a silent looping player alive so the engine resumes instantly. If it keeps running while paused/stopped in background, that's background audio used for something other than its intended purpose (2.5.4). A real case: a metronome app's silent keep-alive kept running while its paused Live Activity was visible.

**Fix:** stop the engine and deactivate the `AVAudioSession` when backgrounded and not playing; check pause, stop, didEnterBackground and interruption-end paths. If something (Live Activity, timer chimes) must keep audio alive, cap it with a timeout.

## HIGH

### A $0 non-consumable "trial" is fragile

One app originally shipped a `$0` non-consumable "7-day trial" product with client-side expiry. Problems: it's a real permanent purchase on the Apple ID (can't be reset in TestFlight), it confuses reviewers about what is being bought, and it doesn't use any of Apple's trial plumbing.

**Fix:** auto-renewable subscription with an introductory offer (Free, 1 week). Advertise the trial only when `product.subscription?.isEligibleForIntroOffer` is true, otherwise show the plain subscribe button. Optionally keep a lifetime non-consumable alongside.

### Purchases belong to the Apple ID, not the install

Deleting and reinstalling the app NEVER clears purchases. In TestFlight, non-consumables can't be reset and subscriptions renew in accelerated time (a yearly sub renews roughly hourly, a limited number of times), so "fresh user" testing on a TestFlight account is basically impossible after the first purchase.

**Fix:** for new-user tests use the Xcode StoreKit configuration (Debug > StoreKit > Manage Transactions, delete transactions, reset eligibility), or a dedicated Sandbox Tester with Clear Purchase History in App Store Connect.

### Paywall price not the loudest thing (3.1.2)

"The amount that will be billed must be the most prominent pricing element in the layout." Big bold "Start Free Trial" with a tiny grey "$9.99/year" is a common 3.1.2 rejection.

**Fix:** "7 days free, then $9.99/year" as the main line, trial CTA wording secondary. Details: pre-submission-checklist Section 13.

### Pre-submit business blockers nobody checks

Things that block signing, IAP or distribution and live outside the code:
- Paid Applications Agreement not Active, or a pending Program License Agreement update not accepted (blocks signing/uploads and IAP)
- EU DSA trader status not set (app removed from EU storefronts; or deselect EU)
- Description with stale claims ("No subscriptions" after adding one, features that don't exist, an old price in a screenshot)

**Fix:** check ASC home banners + Business section, Pricing and Availability, and re-read the description against the build before every submit.

### App Review replies are boilerplate; DTS gives engineering answers

Resolution Center replies to "how do I make this work on iPad?" come back as a restated guideline. For a code-level question, file a DTS (Developer Technical Support) request; it's answered by engineers.

**Fix:** use Resolution Center for "here's what changed", DTS for "how is this API supposed to behave".

### Hardcoded server URLs vs Info.plist `$(BASE_URL)`

Common pattern: backend URL hardcoded as `https://api.example.com` in Swift. Then a TestFlight build accidentally points at localhost because someone left a `#if DEBUG` branch hardcoded too.

**Fix:** centralize the base URL in Info.plist via `$(BASE_URL)` referencing a Build Configuration (`Debug.xcconfig` and `Release.xcconfig`). Now Debug builds hit dev, Release builds hit prod, and there's no way to ship the wrong one.

### Privacy Manifest (PrivacyInfo.xcprivacy) required for required-reason APIs

Since 2024-05-01, approved reasons are required when your code or a bundled SDK calls a "required reason" API: `UserDefaults`, file timestamp APIs, system boot time (`mach_absolute_time`, `systemUptime`), disk space, active keyboards. It is not a blanket rule for apps that call none of them, but nearly every app uses `UserDefaults`.

Without the declaration, the upload goes through but you get an ITMS-91053 "Missing API declaration" email and the submission is blocked.

**Fix:** add `PrivacyInfo.xcprivacy` at the project root, declare reason codes for the required-reason APIs you call. See Apple's list at developer.apple.com/documentation/bundleresources/privacy_manifest_files.

### iPad-stretched-iPhone layouts

Universal apps get tested on iPad Air by Apple reviewers. A SwiftUI layout that fills the entire screen with `.frame(maxWidth: .infinity)` on a 1024pt-wide iPad looks like a stretched iPhone. Reviewer flags 4.2 Minimum Functionality or Guideline 4 Design. (iPhone-only apps: see the CRITICAL compatibility-mode entry above.)

**Fix:** cap your reading column on iPad (e.g. `iPadContentMaxWidth: CGFloat = 520`) and let the background fill edge-to-edge, or build a real regular-width layout (two-pane, inline grids). Disclose the choice in Notes for Review. Then test resizable windows (iPadOS 26) at minimum size.

### Widget timeline not refreshing after app updates

WidgetKit's timeline is cached per kind. When the main app pushes new data into the shared container, the widget doesn't automatically know. If your widget renders stale data after the app has fresh data, the user perceives a broken widget.

**Fix:** call `WidgetCenter.shared.reloadTimelines(ofKind: "YourWidgetKind")` from the main app after writing new data to the shared container. Also configure the widget's TimelineProvider to use `policy: .after(nextRefreshDate)` for predictable refresh windows.

### TestFlight build number reuse

You CANNOT reuse a build number on TestFlight. If you uploaded build 21, archived it, and then realize you need to fix something, your next upload must be build 22 (or 21.1 if you use float versioning). App Store Connect refuses the upload silently in some Xcode versions.

**Fix:** `agvtool new-version -all <N+1>` before every archive. Never roll back the number.

## MEDIUM

### Double horizontal padding in nested view modifiers

Symptom: an icon you placed in a corner ends up further from the edge than expected. Cause: padding applied to a parent and an inner HStack both add up. Fix by removing one or factoring out the layout.

Real example: the Settings gear icon was 48pt from the screen edge instead of 24pt because the `ZStack` had `.padding(.horizontal, mastheadHorizontal)` AND the inner gear-HStack also had `.padding(.horizontal, mastheadHorizontal)`.

### Forgetting to mark decorative views accessibilityHidden

Decorative elements (rule ornaments, divider images, background grain) become VoiceOver noise if not marked `accessibilityHidden(true)`. The user hears "rule ornament" or "olive branch" interrupting headlines.

**Fix:** every `Image`, `Rectangle`, `Shape`, or background overlay that exists for visual purposes only gets `.accessibilityHidden(true)`. Real content (headlines, body, buttons) does not.

### NotificationCenter delegate not set early enough

If you need `UNUserNotificationCenter.willPresent` to filter notifications client-side (e.g. per-edition gating), you MUST set the delegate in `application(_:didFinishLaunchingWithOptions:)` BEFORE the first notification can arrive. Setting it later (e.g. in a SwiftUI `.onAppear`) misses notifications that come in during cold launch.

**Fix:** in your AppDelegate's `didFinishLaunchingWithOptions`, set `UNUserNotificationCenter.current().delegate = self` as the first line.

### Strict concurrency: `nonisolated` for protocol conformance

If your AppDelegate conforms to `UNUserNotificationCenterDelegate` under Swift 6 strict concurrency, you'll get an error: "conformance crosses into main actor-isolated code." Adding `nonisolated` to delegate methods fixes it (the underlying APIs like UserDefaults are thread-safe anyway).

### Cross-target file sharing in Xcode 16+ sync-root-group

If your widget extension uses Xcode 16's `PBXFileSystemSynchronizedRootGroup`, you can drop files into the widget folder and they're auto-included in the widget target. But to share Swift files with the main app, you need explicit `PBXBuildFile` entries in `project.pbxproj` referencing the same `PBXFileReference` UUID; Xcode's UI doesn't make this obvious.

### Hebrew/RTL apps still need an English LocalizationStrings

Even if your app is Hebrew-primary and you have no English UI, App Store Connect may fall back to English labels for some metadata (e.g. push notification action button text). If you haven't provided English localizations, those labels render as the raw key. Reviewer may not flag it, but it looks broken.

**Fix:** provide a minimal English `Localizable.strings` even for Hebrew-primary apps. Or set `CFBundleDevelopmentRegion` to `he` and explicitly disable English where possible.

## Investigation patterns (when something silently fails)

### Widget extension not appearing in gallery

Run sequence to diagnose:
1. `ls -la .../YourApp.app/PlugIns/`: verify `YourWidgetExtension.appex` is embedded
2. `codesign -d --entitlements :- .../YourWidgetExtension.appex`: verify entitlements present (note: for sim builds, entitlements live in the binary's `__TEXT,__entitlements` section, not codesign metadata)
3. `xcrun simctl spawn <SIM_ID> log show --last 5m --predicate 'eventMessage CONTAINS "YourWidget"'`: look for `installd: Ignoring app extension because it doesn't work on this OS version` (deployment target issue) or any other diagnostic
4. Check `IPHONEOS_DEPLOYMENT_TARGET` matches main app

### Custom URL scheme deep-link not opening app

Run sequence:
1. Verify `CFBundleURLTypes` in Info.plist registers the scheme
2. From a different app or Safari, try the URL → if Safari shows "address not understood", the scheme isn't registered
3. Check the app's `.onOpenURL { url in ... }` handler is called (add a logger)
4. For widget deep-links: verify `widgetURL(URL(string: "yourapp://...")!)` is on the widget view, not on a wrapper

### Push notifications not arriving

Run sequence:
1. Verify `aps-environment = development` (Debug) or `production` (Release) in entitlements
2. Verify APNs token actually reaches the backend (logger.info on registration POST)
3. Use `xcrun simctl push <SIM_ID> <bundleID> payload.json` to send a local push and confirm it surfaces. This eliminates server-side variables
4. Check `UNUserNotificationCenter.current().getNotificationSettings` returns `authorizationStatus = .authorized`
