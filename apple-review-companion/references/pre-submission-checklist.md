# Pre-Submission Checklist

The exhaustive list of things to verify before clicking Submit in App Store Connect. Organized by category. Each item has a quick check (the "how do I verify this") and a fail mode (what happens if you skip it).

Use this checklist in `audit` mode: the skill runs through it programmatically against your project. Or run through it manually before submission as a defensive measure.

Last verified: 2026-10-24 (App Review Guidelines "Last Updated: October 16, 2026"; https://developer.apple.com/news/upcoming-requirements/ ; screenshot specs, subscriptions and Accessibility Nutrition Labels pages linked in the relevant sections).

---

## Section 1: Build configuration

### 1.1 Build number bumped beyond last submission

**Check:** `agvtool what-version` in project root. Number must be higher than the build you last uploaded to App Store Connect.
**Fail mode:** App Store Connect refuses the upload, you waste an archive cycle.
**Fix:** `xcrun agvtool new-version -all <N+1>` from project root.

### 1.2 Build number consistent across all targets

**Check:** `grep -c "CURRENT_PROJECT_VERSION = <N>;" *.xcodeproj/project.pbxproj`: count should equal the number of target configurations (typically 2 per target: Debug + Release).
**Fail mode:** Mismatch between main app and widget extension causes upload rejection.
**Fix:** always use `agvtool -all`, never edit individual target build settings.

### 1.3 Marketing version follows semver

**Check:** `agvtool what-marketing-version` shows your `CFBundleShortVersionString`. For initial release: `1.0`. For bug-fix: `1.0.1`. For feature update: `1.1.0`.
**Fail mode:** App Store Connect rejects with "version must be higher than current public version" if you forget to bump.
**Fix:** `xcrun agvtool new-marketing-version 1.0.1`.

### 1.4 Deployment target consistent across targets (or intentionally different with reason)

**Check:** `grep "IPHONEOS_DEPLOYMENT_TARGET" *.xcodeproj/project.pbxproj`. All targets should match unless intentional. Widget extensions defaulted to the host SDK version when created; that's a bug, not a feature.
**Fail mode:** Widget extension fails to install on lower iOS versions; user sees no widget in gallery. Reviewer sees no widget. Vague 4.2 rejection follows.
**Fix:** match widget deployment target to main app target.

### 1.5 Bitcode disabled (still relevant in 2026)

**Check:** Build Settings → Build Options → Enable Bitcode = NO (this is now the default but legacy projects may still have it ON).
**Fail mode:** Larger uploads, possible compatibility issues with current Xcode.

### 1.6 Architectures match Apple's current requirements

**Check:** `arm64` is required. `arm64e` optional. `x86_64` for simulator only, never in release builds. Run `lipo -info` on the binary in your archive to verify.
**Fail mode:** Archive may include unnecessary architectures, inflating download size.

---

## Section 2: Info.plist

### 2.1 Every `NS*UsageDescription` matches an actually-used capability

**Check:** Grep Info.plist for every `NS*UsageDescription`. For each, search the codebase for the corresponding API call. Conversely, grep the codebase for every framework that requires a usage description and verify the string is in Info.plist.
**Fail mode:** Declare a string for an API you don't use → reviewer asks why the permission. Use an API without a string → app crashes on permission prompt.
**Common misses:** `NSLocalNetworkUsageDescription` for Bonjour, `NSPhotoLibraryAddUsageDescription` for write-only photo saves, `NSMicrophoneUsageDescription` for any AVFoundation audio capture.

### 2.2 `CFBundleURLTypes` registered if any custom URL scheme is used

**Check:** if you use `widgetURL(URL(string: "yourapp://..."))` or any `.onOpenURL` handler, you MUST register the scheme in `CFBundleURLTypes`.
**Fail mode:** Deep links silently fail; widget taps don't open the app at the right view.

### 2.3 `ITSAppUsesNonExemptEncryption` set correctly

**Check:** If your app does NOT use cryptography beyond HTTPS, set `ITSAppUsesNonExemptEncryption = NO`. If it does, set to YES and prepare for the export compliance flow.
**Fail mode:** Without this key, App Store Connect asks export compliance questions on every submission.

### 2.4 `LSRequiresIPhoneOS = YES`

**Check:** Default since iOS 9, but verify. Required for iOS apps.

### 2.5 Supported orientations declared

**Check:** `UISupportedInterfaceOrientations` for iPhone and `UISupportedInterfaceOrientations~ipad` for iPad. iPad apps almost always need landscape + portrait both.
**Fail mode:** iPad reviewer rotates the device, app locks to portrait → 4.2 minimum functionality rejection.

### 2.6 Custom fonts registered via `UIAppFonts`

**Check:** every custom .ttf or .otf file in the app bundle must be listed in `UIAppFonts`. Widget extensions need their OWN `UIAppFonts` entry (extensions don't inherit from the host app).
**Fail mode:** Custom fonts silently fall back to system, design language degrades. Especially painful for Hebrew/non-Latin scripts where the system fallback is often wrong.

---

## Section 3: Entitlements

### 3.1 Push notifications declared correctly

**Check:** Main app `.entitlements` has `aps-environment = development` (for TestFlight/Debug) or `production` (Release/App Store). For Release archives, ensure `production`.
**Fail mode:** TestFlight push works, App Store push doesn't → users report missing notifications post-launch.

### 3.2 App Group identifier consistent across targets

**Check:** Every target that shares data via App Group (main app + widget + share extension) must have IDENTICAL `com.apple.security.application-groups` entries.
**Fail mode:** Widget can't read SwiftData container; shows placeholder data; user perceives broken widget.

### 3.3 Background modes declared if used, and only used for their purpose (2.5.4)

**Check:** If you use background fetch, remote notifications with content-available, or background processing, declare the capability in entitlements + Info.plist `UIBackgroundModes`. Then audit the other direction: Guideline 2.5.4 allows background services only "for their intended purposes". For each declared mode, find the user-facing feature that justifies it.
- `audio`: the app must stop the audio engine and deactivate the session when nothing user-audible is playing (paused, stopped, idle on background). A silent looping player used as a keep-alive is the classic violation. Check every path: pause, stop, didEnterBackground, interruption end. If a Live Activity or timer keeps audio alive while paused, cap it with a timeout.
- `location`, `voip`, `fetch`, `processing`: same test, is it tied to a visible feature?
- Explain each mode in Notes for Review.
**Fail mode:** Missing declaration = background work silently doesn't run. Unjustified or abused mode = 2.5.4 rejection.

### 3.4 Associated Domains for Universal Links (if used)

**Check:** If you have a website that should deep-link into your app, you need `com.apple.developer.associated-domains` with `applinks:yourdomain.com` AND a `apple-app-site-association` file at the domain root.
**Fail mode:** Universal Links silently fall back to the browser.

---

## Section 4: Privacy Manifest (PrivacyInfo.xcprivacy)

Since 2024-05-01, approved reasons are required when your code or a bundled third-party SDK calls a required-reason API. It is not a blanket "every app must have a manifest" rule, but in practice almost every app touches `UserDefaults`, so plan on having one.

### 4.1 PrivacyInfo.xcprivacy file present where required-reason APIs are used

**Check:** `ls YourApp/PrivacyInfo.xcprivacy` or wherever your main target's resources are. Add it to the main target AND to every extension target that itself calls a required-reason API. Verify against the shipped binary: `nm -u` / `strings` on the archive binary for `NSUserDefaults`, `mach_absolute_time`, `systemUptime`, `stat`/`fstat`, `volumeAvailableCapacity`, `activeInputModes`, and make sure each hit has a declared category + reason. An extension that calls none needs no declarations.
**Fail mode:** App Store Connect email "ITMS-91053: Missing API declaration" after upload; submission blocked until fixed.

### 4.2 NSPrivacyAccessedAPITypes declared for every required-reason API

**Check:** Apple's list of required-reason APIs includes:
- `NSPrivacyAccessedAPICategoryUserDefaults`: for any UserDefaults read/write
- `NSPrivacyAccessedAPICategoryFileTimestamp`: for any file timestamp read
- `NSPrivacyAccessedAPICategorySystemBootTime`: for uptime calculations
- `NSPrivacyAccessedAPICategoryDiskSpace`: for disk space checks
- `NSPrivacyAccessedAPICategoryActiveKeyboards`: for active keyboard checks

For each API your app actually uses, declare the category in `NSPrivacyAccessedAPITypes` with an `NSPrivacyAccessedAPITypeReasons` array containing the appropriate reason code.
**Fail mode:** Submission rejected with API misuse warning.

### 4.3 NSPrivacyTracking declared correctly

**Check:** If your app does any cross-app/cross-site tracking, `NSPrivacyTracking = YES` and you must enumerate tracking domains in `NSPrivacyTrackingDomains`. If not, `NSPrivacyTracking = NO`.
**Fail mode:** App Privacy nutrition mismatch with manifest → review flag.

### 4.4 NSPrivacyCollectedDataTypes: every data type the app collects

**Check:** Even if you only collect a device APNs token, declare it. The categories include device identifiers, contact info, location, financial info, etc.
**Fail mode:** Mismatch with App Privacy nutrition label → review flag.

---

## Section 5: App Privacy nutrition label (App Store Connect)

This is separate from the Privacy Manifest. The nutrition label is what users see on the App Store product page. The Privacy Manifest is what the binary declares.

### 5.1 Every data type declared with truthful answers

**Check:** "Do you or your third-party partners collect data from this app?" → answer truthfully. Even if it's just a device APNs token for push, that's "Identifiers > Device ID."
**Fail mode:** Apple cross-checks against Privacy Manifest and known SDKs. Mismatch = rejection.

### 5.2 Tracking explicitly declared (or denied)

**Check:** "Is the data used to track the user?" → for most indie apps, NO. If YES, requires App Tracking Transparency prompt.
**Fail mode:** Forgetting the ATT prompt for declared tracking = 5.1.2 rejection.

### 5.3 Privacy Policy URL is live + matches the privacy label

**Check:** the URL you provided in App Store Connect must resolve to a real Privacy Policy page. The policy text must be consistent with the nutrition label.
**Fail mode:** Reviewer follows the link, sees a 404 or a Lorem Ipsum draft = rejection.

---

## Section 6: Screenshots and metadata

### 6.1 Screenshots for required device sizes

Source: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/ (verified 2026-10-24)

**Check:**
- **iPhone (required):** "iPhone with Dynamic Island (medium display)" class, 1206x2622 or 1179x2556 portrait (shoot on iPhone 17 / 17 Pro simulator). If that set is absent, App Store Connect falls back to the Face ID large display set (e.g. 1284x2778). The old "just give 6.5/6.7/6.9 inch" advice is outdated.
- **iPad 13" (required if the app runs natively on iPad):** 2064x2752 or 2048x2732 (portrait) / landscape equivalents. 11" captures (1640x2360) are not accepted for the 13" slot.
- **iPhone Duo (upcoming):** "Starting in April 2027, screenshots will be required for any app using the iOS 27.1 SDK or later." Outer display 1398x2034, inner 2007x2853. Revisit when moving to the iOS 27.1 SDK.
**Fail mode:** Submission cannot proceed without the required set.

### 6.2 Screenshots represent actual app behavior and current pricing

**Check:** Apple checks. Screenshots showing functionality the app doesn't have, or an old UI, = 2.3 / 2.3.1(a) inaccurate metadata. Prices, terms or "free" claims inside screenshots, names or subtitles = 2.3.7. Never put a paywall screenshot in the App Store set; a stale price there is both a false price and a 2.3.7 issue. Regenerate screenshots from the exact build you submit.
**Fail mode:** Rejection under 2.3.1(a) or 2.3.7. (Note: 2.3.10 is about mentioning other platforms' names/imagery, not "misleading screenshots".)

### 6.3 First 3 screenshots are the install-decision shots

**Check:** App Store install sheet on iPhone shows the first 3 screenshots. Make them count.
**Fail mode:** N/A for review, but affects conversion.

### 6.4 Description text matches the app's actual content

**Check:** Don't claim features that aren't in the binary. Don't translate your marketing site verbatim. Grep the code for each bullet in the description. Watch for stale claims left over from an earlier business model or cut feature ("No subscriptions" after adding a subscription, "Haptic feedback on every beat" when haptics only fire on drag, "configurable" when it's fixed). Mark which features need a purchase (2.3.2).
**Fail mode:** 2.3 / 2.3.1(a) inaccurate metadata rejection.

### 6.5 Keywords field optimized (100 char limit)

**Check:** Use the field. Comma-separated, no spaces between. Don't repeat words from your app name or description (Apple already indexes those).

### 6.6 Categories accurate

**Check:** Primary + Secondary category accurate. News apps go in News; not Entertainment.
**Fail mode:** Wrong category = lower discoverability + occasional review flag.

### 6.7 Age rating questionnaire honest (5-tier system)

Source: https://developer.apple.com/news/upcoming-requirements/

**Check:** Ratings are now 5 tiers: 4+, 9+, 13+, 16+, 18+. The updated questionnaire (required since 2026-01-31) adds questions on in-app controls (parental controls, age assurance), capabilities (UGC, messaging, web access, ads), medical/wellness topics and violent themes. Social media questions were added 2026-07-09 and are mandatory from September 2026; apps with social feeds get a minimum of 13+ and a Social Media descriptor (detail from third-party coverage, e.g. https://9to5mac.com/?p=1060255; confirm wording in ASC). A user-initiated Share sheet export is not a social feed. Answer every question for each new version, don't assume old answers carried over.
**Fail mode:** Can't submit with an incomplete questionnaire; rating that understates content = 2.3.6 / 1.x rejection or post-launch reports.

### 6.8 Accessibility Nutrition Labels (voluntary, will become mandatory)

Source: https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels/

**Check:** Nine features can be claimed per device: VoiceOver, Voice Control, Larger Text (supports at least 200%), Dark Interface, Differentiate Without Color Alone, Sufficient Contrast, Reduced Motion, Captions, Audio Descriptions. Claim a feature ONLY if all common tasks (launch, onboarding, sign-in, purchase, settings, the main function) work with it. Quick code signals: fixed `.system(size:)` fonts = no Larger Text; no `accessibilityReduceMotion` = no Reduced Motion; gesture-only core controls without `accessibilityAdjustableAction` = no VoiceOver. A dark-only app can usually claim Dark Interface. Skipping the labels is allowed today.
**Fail mode:** Over-claiming is inaccurate metadata under 2.3.

### 6.9 Support URL gives an easy way to contact you (1.5)

**Check:** Guideline 1.5 (Developer Information): the Support URL must offer an easy way to contact the developer. Put a support email or contact form on the page; a GitHub-issues-only page (requires an account) is weak. Every page linked from the app returns 200.
**Fail mode:** 1.5 rejection, or reviewer flags a dead support link under 2.1.

---

## Section 7: Build content integrity

### 7.1 Debug code not shipping

**Check:** Grep for `print(` statements, `assert(` in release paths, `#if DEBUG` branches that should be `#if !DEBUG`.
**Fail mode:** Performance issues, debug strings visible to users.

### 7.2 Test fixtures and dev environments excluded

**Check:** No `localhost:8000` URLs in release. No test API keys. No mock data.
**Fail mode:** TestFlight app pointed at dev backend, real users hit it on launch day.

### 7.3 Frameworks linked are minimal

**Check:** Build Phases → Link Binary with Libraries: every entry should be used. Unused frameworks bloat the binary and increase scan time.

### 7.4 Third-party SDKs declared in Privacy Manifest

**Check:** Apple maintains a list of SDKs that require Privacy Manifests. If you use one (e.g. analytics, ads), the SDK's own manifest must be included.
**Fail mode:** Submission rejected with SDK manifest missing warning.

### 7.5 Scan the shipped binary, not just the source

**Check:** Source-level `#if DEBUG` reviews miss things. On the archive (`Products/Applications/App.app/App`):
- `strings App | grep -iE "uitest|mock|seed|forcePro|localhost|staging"` for launch args, test hooks, mock stores, screenshot seeders, dev URLs
- `nm App | grep -i <TestHookTypeName>` for test-only types that leaked into Release
- `find App.app -name "*.storekit"` must be empty
- required-reason API imports (see 4.1) match the manifest
- the only URLs in the binary are ones you expect (legal pages, your API)
**Fail mode:** A reviewer-reachable debug path, a force-unlock flag, or a mock store in Release = 2.1 / 2.3.1 rejection or a free-Pro exploit.

---

## Section 8: Test on actual hardware

### 8.1 Cold launch on a 3-year-old iPhone

**Check:** Fresh install on an older device. Measure time to interactive feed.
**Fail mode:** Slow launch on older hardware = 4.2 slowness rejection.

### 8.2 iPad: orientation, window resizing, and iPhone-only compatibility mode

**Check:**
- Launch on iPad. Rotate. Both orientations should be usable.
- iPadOS 26: `UIRequiresFullScreen` is deprecated and apps can't opt out of resizing (TN3192: https://developer.apple.com/documentation/technotes/tn3192-migrating-your-app-from-the-deprecated-uirequiresfullscreen-key). Turn on Windowed Apps / Stage Manager, drag the window to its minimum size, check every main screen, sheets and the paywall. A narrow window gives compact width, i.e. your iPhone layout, possibly with a different tab bar placement.
- iPhone-only apps (`TARGETED_DEVICE_FAMILY = 1`): 2.4.1 says iPhone apps should run on iPad, and reviewers DO test them on iPad in compatibility mode. Run the app on an iPad simulator (e.g. iPad Air 11" M3, latest iPadOS) and check that nothing at the bottom sits under the floating tab bar.
**Fail mode:** Layout breaks on landscape / small window / compatibility mode = Guideline 4 (Design) or 4.2 rejection. A real iPhone-only app was rejected under Guideline 4 for exactly this (see common-gotchas).

### 8.3 Dark mode + Light mode

**Check:** Switch system appearance. Both modes should be readable. If you opted out of dark mode, declare `UIUserInterfaceStyle = Light` in Info.plist.
**Fail mode:** Dark mode renders unreadable text = 4.0 design rejection.

### 8.4 VoiceOver pass

**Check:** Enable VoiceOver in iOS Settings, navigate the app. Decorative elements should be `accessibilityHidden(true)`. Buttons should announce their action. Core controls driven by gestures need an `accessibilityAdjustableAction` or equivalent.
**Fail mode:** No guideline rejects an app for weak VoiceOver support today (1.5 is Developer Information, not accessibility). The real exposure is claiming VoiceOver in Accessibility Nutrition Labels (6.8) when it doesn't work for all common tasks, which is policed as inaccurate metadata under 2.3.

### 8.5 Airplane mode behavior

**Check:** Enable airplane mode mid-session. The app should degrade gracefully (cached content visible, errors are user-friendly).
**Fail mode:** Crash on no-network = 2.1 rejection.

---

## Section 9: Backend and infrastructure

### 9.1 Production endpoints reachable from external networks

**Check:** From a non-developer network (mobile data), hit your API endpoint. Should respond sub-second.
**Fail mode:** "App appears unresponsive" rejection if reviewer's network is slow + your backend cold-starts.

### 9.2 Push notification token registration confirmed end-to-end

**Check:** Cold-install on a real device, register, verify the device token reaches the backend.
**Fail mode:** No push notifications post-launch.

### 9.3 No backend secrets in the binary

**Check:** Grep the .ipa for API keys, server credentials. Use `strings` on the binary if needed.
**Fail mode:** Security disclosure, abuse of leaked keys.

---

## Section 10: Final pre-flight before clicking Submit

- Notes for Review filled in with a real walkthrough (see `notes-for-review-template.md`)
- Build attached in App Store Connect (not just uploaded, actually attached to this version)
- Screenshots attached for all required device sizes
- Localizations attached for every supported language
- App Privacy nutrition complete
- Age rating questionnaire complete
- Pricing and Availability set (free or paid, countries selected)
- Promotional Text written (170 char limit, can be updated post-launch without resubmission)
- Description written
- Keywords written
- Support URL live
- Privacy Policy URL live and matches nutrition label
- Copyright field populated (just `© [Year] [Your Name]`)
- Contact information current (Apple uses it for review questions)
- Agreements: Paid Applications Agreement Active, and any pending Program License Agreement update accepted by the Account Holder (an unaccepted PLA blocks signing/uploads and IAP; check Business and the ASC home banner)
- IAPs / subscriptions: each "Ready to Submit" with localization, review screenshot and review notes, and selected under "In-App Purchases and Subscriptions" on the version page (first subscription must ship with a binary)
- EU DSA trader status set, or the 27 EU storefronts deselected in Pricing and Availability (Section 12.6)
- Age rating answered on the new 5-tier questionnaire, including social media questions (6.7)
- Accessibility Nutrition Labels: claimed honestly or left blank (6.8)
- Description and screenshots re-read against the build one last time: no stale claims, no prices in screenshots

When all the above are green, click Submit.

---

## Section 11: AI app specific (Guideline 5.1.2(i), live since Nov 13, 2025)

If your app sends ANY user data (prompts, images, audio, location, anonymized analytics) to a third-party AI provider (OpenAI, Anthropic, Google, Cohere, Mistral, etc.), the following are mandatory.

### 11.1 First-launch AI consent screen

**Check:** before the first AI call ever, the app must show a screen that:
- Names the AI provider explicitly
- Lists the categories of data being sent
- States that the data leaves the device
- Links to your Privacy Policy
- Requires an explicit affirmative action to proceed

**Fail mode:** Guideline 5.1.2(i) rejection. This is the fastest-growing rejection category in 2026.

### 11.2 App Privacy nutrition label declares AI data flow

**Check:** in App Store Connect → App Privacy, declare every data type sent to the AI provider AND the third party as a data recipient.
**Fail mode:** reviewer compares the nutrition label to your binary's network behavior. Mismatch = rejection.

### 11.3 Privacy Policy names the AI provider

**Check:** the policy text must list the AI provider by name AND describe what data is sent.
**Fail mode:** reviewer follows the policy URL and verifies. Mismatch = rejection.

### 11.4 Consent withdrawal in-app

**Check:** Settings must provide a way to revoke AI consent (and the app must handle "no consent" gracefully by falling back to non-AI features instead of crashing).
**Fail mode:** 5.1.1(ii) rejection on "no easily accessible withdrawal."

### 11.5 If you switch AI providers, update everything

**Check:** if you swap OpenAI for Anthropic mid-cycle, the consent screen, the policy, the nutrition label, and the manifest all need to update in the same release.
**Fail mode:** Sentry-flavored 5.1.2 rejection where the binary calls one provider but the metadata names another.

---

## Section 12: 2026-specific hard requirements

### 12.1 iOS 26 SDK mandatory (since April 28, 2026)

**Check:** binaries uploaded to App Store Connect must be built with Xcode 26 / iOS 26 SDK. Verify via `xcodebuild -version` and the SDK path in your archive.
**Fail mode:** binary rejected at upload with "outdated SDK" error.
**Note:** this does NOT mean you must adopt Liquid Glass UI or any iOS 26 features. You can keep your minimum deployment target at iOS 17 while building against the iOS 26 SDK. See [iOS 26 SDK explainer](https://stora.sh/blog/2026-04-01-ios-26-sdk-deadline-liquid-glass-ready).

### 12.2 Liquid Glass adoption is NOT mandatory

**Check:** widely misreported in the dev community as mandatory. It is not. Apps can opt to keep older appearance via compat hooks.
**Fail mode:** no rejection for not adopting Liquid Glass. But adopting it for the wrong reason wastes a refactor cycle.

### 12.3 Privacy Manifest enforcement is on

See Section 4. Since 2024-05-01, approved reasons are required for required-reason APIs used by your code or bundled SDKs. (An earlier version of this skill claimed a "Feb 2025, App Store Connect refuses upload" gate; it is not on Apple's upcoming-requirements page and was dropped.)

### 12.4 Screenshot requirements (updated 2026)

See 6.1. Required: iPhone "Dynamic Island (medium display)" 1206x2622 / 1179x2556, plus iPad 13" 2064x2752 / 2048x2732 if the app runs natively on iPad. iPhone Duo screenshots required from April 2027 for apps built with the iOS 27.1 SDK or later.

### 12.5 Minimum deployment target iOS 13 (since 2026-09-09)

**Check:** iOS/iPadOS uploads must target iOS 13 or later. Check `IPHONEOS_DEPLOYMENT_TARGET` on every target.
**Fail mode:** Upload rejected.
Source: https://developer.apple.com/news/upcoming-requirements/

### 12.6 EU Digital Services Act trader status

**Check:** App Store Connect > Business (or the app's Pricing and Availability) asks whether you are a trader. Required for EU distribution: new apps since 2025-02-17, updates since 2024-10-16. Without it the app is removed from / not offered on EU storefronts. A trader must publish address, phone and email on the product page. If you don't want to publish that, deselect the 27 EU member states in Pricing and Availability (non-EU EEA countries are outside DSA scope; whether ASC still prompts when no EU country is selected is unverified).
**Fail mode:** App silently missing from EU storefronts, or submission blocked on the trader prompt.
Source: https://developer.apple.com/news/upcoming-requirements/

### 12.7 Age rating 5-tier system and social media questions

See 6.7. New questionnaire mandatory since 2026-01-31; social media questions mandatory from September 2026.

---

## Section 13: In-App Purchase and subscriptions (3.1.1 / 3.1.2)

Sources: https://developer.apple.com/app-store/subscriptions/ ; Guidelines 3.1.1, 3.1.2 (Last Updated 2026-10-16)

### 13.1 Paywall / sign-up screen disclosures (3.1.2)

**Check:** before purchase, the paywall shows:
- subscription name, duration, and what the user gets
- full renewal price, localized (use `product.displayPrice`, never a hard-coded "$4.99")
- for a free trial: trial length AND the price after the trial ("7 days free, then $9.99/year")
- auto-renew notice, cancel-at-least-24-hours-before notice, how to cancel
- Restore Purchases button (paywall, and ideally Settings)
- Manage Subscription entry while subscribed (`.manageSubscriptionsSheet`)
- links to Terms of Use (EULA) and Privacy Policy, functional
**Fail mode:** 3.1.2 rejection.

### 13.2 Billed amount is the most prominent pricing element

**Check:** Apple: "the amount that will be billed must be the most prominent pricing element in the layout." If the button title says "Start 7-Day Free Trial" in headline bold and "$9.99/year" sits underneath in caption at 60% opacity, that's a common 3.1.2 rejection. Make the billed amount the large line ("7 days free, then $9.99/year") and the trial wording secondary. Same for per-month breakdowns of an annual price: the annual billed amount must dominate.
**Fail mode:** 3.1.2 rejection citing misleading pricing.

### 13.3 Terms + Privacy in the app AND in App Store metadata

**Check:** "app and App Store metadata must include links to your Terms of Use and Privacy Policy." In ASC: Privacy Policy URL field set, and Terms either in the Description text or as a custom License Agreement (EULA) in App Information. Hosted Terms must describe the current model (price, trial, auto-renew, lifetime option if any).
**Fail mode:** 3.1.2 rejection, very common on first subscription submissions.

### 13.4 Products attached, complete and loadable

**Check:**
- Each IAP / subscription: localization, review screenshot (current price, not an old one), review notes, status Ready to Submit
- Subscription group has a localization
- The first subscription must be submitted together with a new app version: select it under "In-App Purchases and Subscriptions" on the version page before Submit
- Old/unused products (e.g. a retired $0 "trial" non-consumable) not attached
- Intro offer configured if the paywall advertises a trial
**Fail mode:** reviewer sees "Couldn't load purchase options" or an empty paywall = 2.1(b) incomplete IAP rejection.

### 13.5 Paywall must be dismissable and survive product-load failure

**Check:** close button on every paywall presentation; the app is usable without paying (free tier or at least the non-gated parts). `Product.products(for:)` wrapped in a timeout (~10 s) with an error state and Retry, never an infinite spinner. This matters most at review time, when products may not have propagated yet.
**Fail mode:** 2.1 (reviewer can't proceed) or 3.1.2 / 5.6 (forced paywall).

### 13.6 Trials: use an intro offer on an auto-renewable subscription

**Check:** a free trial = an introductory offer (Free, e.g. 1 week) on an auto-renewable subscription. Advertise the trial only when `product.subscription?.isEligibleForIntroOffer` is true; otherwise show the plain subscribe button. A $0 non-consumable "trial" product with client-side expiry is fragile (non-refundable state, can't be reset in TestFlight, reviewer confusion about what's being "bought"); avoid it for new apps.
**Fail mode:** misleading-trial 3.1.2 rejection, or a trial shown to users who will be charged immediately.

### 13.7 Entitlement edge cases

**Check:** grace period, billing retry, revocation/refund, expired subscription, lifetime + subscription both owned (warn that buying lifetime doesn't cancel the subscription). Subscription must provide ongoing value (3.1.2(a)); for offline features, say in Notes for Review what's ongoing (continuous updates, tracking) and offer a lifetime alternative if possible.

### 13.8 Monthly with 12-month commitment (optional billing plan)

**Check (only if used):** a billing plan on an annual subscription where the user pays monthly for a 12-month commitment. Requires iOS 26.4+ / Xcode 26.5+; not available in the US or Singapore; 12 payments totaling between 1x and 1.5x the upfront annual price; the paywall must show the monthly payment AND the total commitment before purchase. Details from third-party docs (https://www.revenuecat.com/docs/subscription-guidance/apple-monthly-with-commitment), confirm on Apple's page before building.
**Fail mode:** 3.1.2 rejection if the total commitment isn't disclosed.

### 13.9 Testing purchases as a fresh user

**Check:** purchases belong to the Apple ID, not the install. Deleting and reinstalling never clears them. In TestFlight, non-consumables can't be reset and subscriptions renew in accelerated time (a yearly sub renews every hour or so, a limited number of times). For a true first-run test:
- Xcode StoreKit configuration file: Debug > StoreKit > Manage Transactions, delete transactions, toggle intro eligibility
- or a dedicated Sandbox Tester (Settings > Developer > Sandbox Apple Account on device) with Clear Purchase History in ASC
**Fail mode:** you ship a paywall you never saw in the "new user" state; the reviewer is the first to see the broken path.

