# Rejection Playbook

For each common rejection pattern: the verbatim Apple guideline text, what triggered it, how to respond, and what NOT to do.

Apple guideline text quoted from the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/). Last verified: 2026-10-24 (guidelines "Last Updated: October 16, 2026"). Guideline numbers move between revisions; re-check the live page before citing a sub-number in a reply.

**Before replying:** Resolution Center replies are mostly boilerplate restatements of the guideline. Use them to say what changed. For an engineering question (how an API behaves on iPad, StoreKit edge cases), file a DTS code-level support request instead; engineers answer those.

---

## Guideline 2.1: App Completeness

### What Apple says

> "Submissions to App Review, including apps you make available for pre-order, should be final versions with all necessary metadata and fully functional URLs included; placeholder text, empty websites, and other temporary content should be scrubbed before submission. Make sure your app has been tested on-device for bugs and stability before you submit it, and include demo account info (and turn on your back-end service!) if your app includes a login. If you are unable to provide a demo account due to legal or security obligations, you may include a built-in demo mode in lieu of a demo account with prior approval by Apple. Ensure the demo mode exhibits your app's full features and functionality. We will reject incomplete app bundles and binaries that crash or exhibit obvious technical problems."

### Most common triggers (ranked by 2025-26 frequency)

1. **Crash on cold launch**: reviewer's iPad, no network, no debugger → app crashes
2. **Backend cold-start**: reviewer hits the API and waits 10s for a response
3. **Demo account broken**: credentials expired, MFA can't be received, backend service was off
4. **Dead URL in Info.plist or Support field**
5. **Placeholder text shipped**: Lorem Ipsum in About screen, "TODO" in error messages

### How to respond

Fix concretely. Don't argue. Reply in Resolution Center with:
- A statement of the exact change you made (file + commit)
- A confirmation you tested the fix on the same device the reviewer used
- The next build number containing the fix

### What NOT to do

- Argue that the reviewer's network was the problem
- Submit a new build before replying (looks like binary-shotgunning)
- Ask the reviewer to test again on a different device

---

## Guideline 2.3: Accurate Metadata

### What Apple says

> "Customers should know what they're getting when they download or buy your app, so make sure all your app metadata, including privacy information, your app description, screenshots, and previews accurately reflect the app's core experience and remember to keep them up-to-date with new versions."

Sub-points most relevant to indie apps:

- **2.3.1(a)**: no hidden, dormant or undocumented features; features and price must be accurately described. "All new features, functionality, and product changes must be described with specificity in the Notes for Review section of App Store Connect (**generic descriptions will be rejected**)." This is the right citation for misleading screenshots, description claims and wrong prices.
- **2.3.2**: if the app includes in-app purchases, the description, screenshots and previews must make clear which items require additional purchase.
- **2.3.3**: "Screenshots should show the app in use, and not merely the title art, login page, or splash screen."
- **2.3.7**: unique app name, 30-character limit; app names, subtitles, screenshots and previews must not include prices, terms, or descriptions that aren't specific to the metadata type. A paywall screenshot with a price in the App Store set violates this.
- **2.3.8**: Icon/screenshot/preview must be appropriate for 4+ even if rating is higher.
- **2.3.10**: don't include names, icons or imagery of other mobile platforms or alternative app marketplaces. (Not the "misleading screenshots" guideline; an older version of this skill got that wrong.)
- **2.3.12**: "Apps must clearly describe new features and product changes in their 'What's New' text. Simple bug fixes, security updates, and performance improvements may rely on a generic description, but more significant changes must be listed in the notes."

### Most common triggers

1. **Screenshot shows feature not in the build**: biggest single 2.3 rejection cause per multiple agency round-ups
2. **Description claims features that don't ship**
3. **Splash-screen-only screenshots** (no actual app UI visible)
4. **App name with marketing fluff or competitor name**
5. **Generic What's New** ("Bug fixes and improvements") when the update has actual new features
6. **Privacy nutrition label mismatch** with what the binary does (see 5.1.1)

### How to respond

- For screenshot rejections: regenerate screenshots from the current build and re-upload
- For description rejections: rewrite to match shipped functionality exactly
- For What's New rejections: list every significant change in plain language

### What NOT to do

- Argue the rejected screenshot is "obviously" the same feature
- Add disclaimers in tiny text instead of fixing the underlying claim

---

## Guideline 4.2: Minimum Functionality (the most frustrating one)

### What Apple says

> "Your app should include features, content, and UI that elevate it beyond a repackaged website. If your app is not particularly useful, unique, or 'app-like,' it doesn't belong on the App Store. If your App doesn't provide some sort of lasting entertainment value or adequate utility, it may not be accepted. Apps that are simply a song or movie should be submitted to the iTunes Store. Apps that are simply a book or game guide should be submitted to the Apple Books Store."

Sub-point most relevant to news/aggregator/digest apps:

- **4.2.2**: "Other than catalogs, apps shouldn't primarily be marketing materials, advertisements, web clippings, content aggregators, or a collection of links."

### Most common triggers

1. **News digest / aggregator** that the reviewer can't read (foreign language or technical content)
2. **Webview wrapper**: even partially, e.g. embedding a few WKWebViews in a SwiftUI app
3. **iPad layout looks like stretched iPhone**: first impression dominates the 4.2 verdict
4. **"App is too simple"**: single-screen apps without obvious differentiated value
5. **Cited even after fixing every concrete issue**: the "vague 4.2" scenario a real 4-rejection saga ended on

### How to respond: the native-features-pack playbook

This is what worked for a non-English news-digest app after 4 rejections. Strategy:

1. **List every native iOS framework your app already uses.** WidgetKit, SwiftData, ShareLink, UNUserNotificationCenter, AVFoundation, BackgroundTasks, etc. The point is to make a 4.2 verdict require the reviewer to disagree with each item explicitly.
2. **Add 3-4 substantial native capabilities if you don't have enough.** What the approved build added: Widget extension, SwiftData offline cache, native Settings with per-edition toggles, native ShareLink. Each one is a 30-second visible feature the reviewer can verify.
3. **Rewrite Notes for Review** as a numbered walkthrough naming each framework in parentheses (see `notes-for-review-template.md` Template 1).
4. **Address the iPad story explicitly.** Either cap your reading column (the approved app capped it at 520pt) or implement a true iPad layout. Don't ship stretched iPhone.
5. **In parallel, file an Appeal** if the prior rejection had no concrete issue. Run both tracks (resubmission + Appeal). The first one to succeed gets you through.
6. **Foreign-language apps**: provide an English-captioned 30-60s demo video link in the Notes for Review. Address the language barrier explicitly.

### What NOT to do

- Argue your app IS useful and the reviewer is wrong
- Cite competitor apps that are also "thin"
- Add 30 useless features hoping volume wins (Apple sees through this)
- Demand a different reviewer

### The real response that worked

The fix build added Widget + SwiftData cache + Settings + ShareLink as a substantial native pack. Build 21 was approved 2026-06-01 with no further rejections. Notes for Review walked the reviewer through each framework explicitly. Appeal was filed in parallel but never received a decision before approval landed.

---

## Guideline 5.1.1: Data Collection and Storage

### What Apple says (most important sub-points)

> **5.1.1(i) Privacy Policies**: every app must link a policy in App Store Connect *and* inside the app; the policy must identify data collected, third parties, and retention/deletion + revocation mechanisms.

> **5.1.1(ii) Permission**: "Apps must also provide the customer with an easily accessible and understandable way to withdraw consent. Ensure your purpose strings clearly and completely describe your use of the data." Paid functionality cannot be gated on granting access.

> **5.1.1(v) Account Sign-In**: "If your app doesn't include significant account-based features, let people use it without a login. If your app supports account creation, you must also offer account deletion within the app."

Related: **5.1.2(i) Data Use and Sharing** (live since Nov 13, 2025): if you send any user data to an external AI provider, you must show a consent screen before first transmission naming the provider and the data shared. Sources: [PTKD on OpenAI / nutrition labels](https://ptkd.com/journal/guideline-5-1-2-data-use-and-sharing-disclosure-for-ai), [arshtechpro on 5.1.2(i)](https://dev.to/arshtechpro/apples-guideline-512i-the-ai-data-sharing-rule-that-will-impact-every-ios-developer-1b0p).

### Most common triggers

1. **Privacy Policy URL is 404 or a Lorem Ipsum draft**
2. **Privacy Manifest mismatch with binary behavior**: declared categories don't match actual API calls
3. **Nutrition label mismatch with manifest**: see common-gotchas
4. **AI provider used without 5.1.2(i) consent screen**: fastest-growing rejection category in 2026
5. **Account creation without account deletion in-app**
6. **Required purpose string missing for an API the app calls**
7. **ATT prompt missing for declared tracking** (or ATT prompt shown but tracking declared as "no")

### How to respond

- Link to the policy and confirm it's live + matches the nutrition label
- For Privacy Manifest mismatches: regenerate the Privacy Report in Xcode Organizer, fix declarations to match actual API usage
- For AI consent: implement the consent screen before first transmission, update the policy and nutrition label, ship a new build
- For account deletion: implement an in-app deletion flow (Apple does not accept "email us to delete your account")

### What NOT to do

- Ship a policy URL pointing to your landing page
- Argue that you don't "really" need a manifest because your SDK is open source
- Use a permission-denied flow that prevents the app from working at all

---

## Guideline 3.1.1: In-App Purchases

### What Apple says (paraphrased)

If your app unlocks features, content, or services that are not core to the platform, IAP is required. External payment links are forbidden (with very narrow exceptions for reader apps, see 3.1.3).

### Most common triggers

1. **Paywall with "Subscribe at our website" link**: classic 3.1.1 fail
2. **External payment links inside the app** (even if just informational)
3. **Steering copy**: "If you sign up at our website you get 10% off" inside the app

### How to respond

- Remove external payment references entirely from the binary
- Implement StoreKit IAPs for any unlock
- For reader apps (news, magazines, books, audio, video, cloud storage): apply for the External Link Account Entitlement separately

### What NOT to do

- Try to hide external payment links in obscure locations
- Cite that Spotify or Patreon does it (they have specific entitlements)

---

## Guideline 3.1.2: Subscriptions

Sources: Guidelines 3.1.2; https://developer.apple.com/app-store/subscriptions/

### What Apple requires (summary)

- Subscriptions must provide ongoing value (3.1.2(a)); period at least 7 days; available across the user's devices.
- Before purchase, clearly show: subscription name, duration, what's included, full renewal price (localized), and for a free trial the trial length plus the price charged after it.
- "The amount that will be billed must be the most prominent pricing element in the layout."
- "App and App Store metadata must include links to your Terms of Use and Privacy Policy."
- Restore Purchases; a way to manage/cancel.
- The first subscription is reviewed together with a new app version.

### Most common triggers

1. **Trial louder than the price**: "Start Free Trial" in bold, "$9.99/year" small and grey
2. **No Terms of Use (EULA) link** in the app or in the App Store description / License Agreement field
3. **Price after trial missing** ("Try free for 7 days" with no "then $X/year")
4. **Subscription not attached to the version** → reviewer sees an empty or failing paywall (also cited as 2.1(b))
5. **Paywall can't be dismissed** or the whole app is locked behind it
6. **"Ongoing value" challenge** for a subscription over offline features

### How to respond

- Fix the layout so the billed amount is the main line; resubmit with a screenshot of the new paywall in the reply
- Add Terms + Privacy links to the paywall footer and the Description, set the Privacy Policy URL field
- Attach the subscription on the version page, make sure it's Ready to Submit with a current review screenshot
- For "ongoing value": explain in plain words what is ongoing (tracking, history, continuous updates) and mention any lifetime alternative

### What NOT to do

- Argue that the price is "visible enough"
- Hard-code prices instead of `product.displayPrice`
- Show the trial to users who aren't eligible (check `isEligibleForIntroOffer`)

---

## Guideline 4: Design (iPad, incl. iPhone-only apps in compatibility mode)

### What Apple says (typical wording)

> "Parts of the app's user interface were crowded, laid out, or displayed in a way that made it difficult to use the app when reviewed on iPad Air 11-inch (M3) running iPadOS 26.4. Specifically, the menu bar overlaps with the toggles at the bottom part of the page and we were unable to access it." (real rejection of an iPhone-only app, April 2026)

### What it means

The reviewer tested on iPad. If the app is iPhone-only, it ran in compatibility mode; iPadOS 26's floating tab bar doesn't reserve bottom safe area for iPhone layouts there. Guideline 2.4.1: iPhone apps should run on iPad. You can't detect iPad at runtime from an iPhone-only app (idiom = `.phone`, size class = compact).

### How to respond

- Add `.safeAreaInset(edge: .bottom, spacing: 0) { Color.clear.frame(height: 0) }` to the `TabView`, or go universal with a real iPad layout
- Test on the exact device + iPadOS from the rejection (simulator is fine), including resizable windows (iPadOS 26, TN3192)
- Reply with a screenshot from that simulator showing the bottom controls reachable

### What NOT to do

- Try to detect iPad and special-case it (it doesn't work in compatibility mode)
- Set `UIRequiresFullScreen` to dodge resizing (deprecated in iPadOS 26)
- Answer "the app is designed for iPhone only"

---

## Guideline 2.5.4: Background modes

### What Apple says

Multitasking apps may only use background services for their intended purposes: VoIP, audio playback, location, task completion, local notifications, etc.

### Most common triggers

1. `audio` background mode with a silent player kept alive when nothing is audible
2. Background location without a visible location feature
3. A declared mode with no feature using it

### How to respond

- Stop the audio engine and deactivate the session when idle in background; remove unused modes
- In the reply and Notes for Review, describe the user-facing feature that needs each mode ("metronome keeps clicking while the phone is locked")

---

## Guideline 4.3: Spam

### What Apple says (paraphrased)

Clone apps, app generation services, copycat apps, and apps that don't materially differ from existing apps will be rejected.

### Most common triggers

1. **App submitted by a different developer than the one who created the content** (4.2.6 + 4.3 overlap)
2. **Multiple apps from the same developer that are near-duplicates**
3. **Template apps from no-code services without significant differentiation**

### How to respond

- Demonstrate substantial original content and design
- If submitted by a service on behalf of content creators, ensure the contracts and metadata are correct

### What NOT to do

- Ship the same app under different brand names
- Use app generation services without committing to real customization

---

## Pattern: vague rejection after concrete issues are fixed

This is how the 4-rejection saga behind this skill played out. The reviewer has rejected you 3+ times with concrete issues, you fixed each, and now they're rejecting with vague language under 4.2 or 2.1 without a specific actionable item.

### What it means

Community pattern: by the 3rd-4th rejection, you may be in front of a more senior reviewer doing a thorough multi-pass scan. They're being thorough rather than dismissive.

### Strategy

1. **Don't just resubmit the last fix.** Audit every category they might escalate to next (privacy manifest, metadata, iPad, IAP, demo) and address all of them.
2. **Add substantial native iOS surface** if the cited guideline is 4.2 (see the native-features-pack playbook above).
3. **Rewrite Notes for Review** as a thorough numbered walkthrough.
4. **File App Review Board appeal in parallel.** Run both tracks.
5. **Be patient.** This phase usually takes 2-4 weeks total.

---

## Pattern: AI-app specific 5.1.2(i) consent rule (live since Nov 13, 2025)

If your app sends ANY user data (even anonymous) to a third-party AI provider, you must:

1. Show a consent screen before the first transmission naming:
   - The provider (OpenAI, Anthropic, Google, Cohere, etc.)
   - The categories of data being sent (prompts, images, audio, location, etc.)
   - That the data leaves the device
2. Update your App Privacy nutrition label to declare the AI data flow
3. Update your Privacy Policy to match

Failing any of these → fast 5.1.2 rejection. This is the fastest-growing rejection category in 2026.

### Implementation pattern

```swift
// First-launch consent screen, before any AI call
struct AIConsentScreen: View {
    @State private var consented = false
    var body: some View {
        VStack {
            Text("We use [Provider Name] to power [feature]")
            Text("Data sent: [explicit list]")
            Text("Read our privacy policy: [link]")
            Button("I agree") {
                UserDefaults.standard.set(true, forKey: "aiConsentGiven")
                consented = true
            }
        }
    }
}
```

Then gate every AI call:

```swift
guard UserDefaults.standard.bool(forKey: "aiConsentGiven") else {
    // Show consent screen
    return
}
// Make AI call
```

---

## Quick decision tree

When the user pastes a rejection:

1. **Parse:** what guideline? what specific words?
2. **Match to playbook section** above
3. **Concrete fix available?** → propose code change + Resolution Center reply
4. **Vague rejection on already-fixed issue?** → native-features-pack playbook + Appeal in parallel
5. **5.1.2(i) AI?** → consent screen + manifest + nutrition label update
6. **3.1.2 subscription?** → price prominence, trial disclosure, Terms/Privacy links, product attached
7. **Guideline 4 on iPad?** → safe-area fix or universal layout, test on the rejection's device + OS
8. **2.3 metadata?** → cite 2.3.1(a) / 2.3.7 correctly, regenerate screenshots from the build, fix description claims
9. **Repeat rejection on same submission ID?** → consolidate every category they might escalate to next

When in doubt: ask the user to share the screenshot Apple included with the rejection (most rejections include one). The screenshot often clarifies what specifically the reviewer was looking at.
