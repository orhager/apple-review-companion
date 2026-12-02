---
name: apple-review-companion
description: "Companion for the entire Apple App Store approval cycle: pre-submission audit, Notes for Review composer, rejection responder, App Review Board appeal helper, and common-gotcha catcher. Activate when the user mentions App Store, Apple submission, TestFlight upload, Apple rejected, Notes for Review, Guideline 4.2, Guideline 3.1.2, App Review Board, Pending Developer Release, Waiting for Review, In Review, paywall / subscription / in-app purchase review, App Store screenshots, age rating, DSA trader status, Accessibility Nutrition Labels, or any iOS submission flow. Built from real rejections: a 4-rejection Guideline 4.2 saga that ended in approval, an iPad-compatibility rejection, and a subscription relaunch."
argument-hint: "[audit | notes | rejection | appeal | gotchas | help] [optional context]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - AskUserQuestion
---

# Apple Review Companion

A pragmatic playbook for surviving Apple's App Store review, built from real submissions: a non-English news-digest app that was rejected 4 times (May-June 2026) and then approved, plus an iPhone-only audio app that got a Guideline 4 iPad-compatibility rejection (April 2026) and later relaunched with subscriptions (October 2026). This is opinionated and concrete. No "best practices" generalities. Every recommendation has a reason that came from getting it wrong.

**Last verified: 2026-10-24** against:
- App Review Guidelines (Last Updated: October 16, 2026): https://developer.apple.com/app-store/review/guidelines/
- Upcoming requirements: https://developer.apple.com/news/upcoming-requirements/
- Screenshot specifications: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/
- Auto-renewable subscriptions: https://developer.apple.com/app-store/subscriptions/
- Accessibility Nutrition Labels: https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels/
- TN3192 (UIRequiresFullScreen deprecated): https://developer.apple.com/documentation/technotes/tn3192-migrating-your-app-from-the-deprecated-uirequiresfullscreen-key

Rules change several times a year. If today is more than ~3 months after the date above, re-check the upcoming-requirements page and the guidelines "Last Updated" date before trusting deadlines or screenshot sizes in this skill.

## When to activate

Activate this skill (without being told explicitly) when the user:
- Is preparing to submit a new build or version to App Store Connect
- Mentions an Apple rejection or pastes rejection email text
- Asks about Notes for Review, screenshots, App Privacy, age rating, Accessibility Nutrition Labels, DSA trader status, or other App Store metadata
- Is building or reviewing a paywall, subscription, free trial, or in-app purchase
- Mentions Guideline 4.2 Minimum Functionality, web wrapper concerns, or "vague rejection"
- Wants to file an Appeal with the App Review Board
- Is in TestFlight → App Store transition
- Asks about iPad-specific issues (including iPhone-only apps on iPad), widget visibility issues, background audio, or other native-feature gotchas

## Five modes

The skill operates in five modes. If the user's intent is unclear, ask via AskUserQuestion (one question, max 4 options) which mode they want.

### Mode 1 (`audit`): Pre-submission audit

When the user is about to submit a build (anything like "I'm ready to submit" or "let's submit"), do an automated review of common Apple gotchas in the project before they upload. This is the "save you from a rejection 30 seconds before clicking Submit" mode.

Actions:
1. Read `Info.plist` for the main target. Check:
   - All `NS*UsageDescription` strings are present for declared capabilities (push, location, photos, microphone, etc)
   - `CFBundleVersion` is bumped beyond the last submitted build
   - `CFBundleShortVersionString` matches the version-bump strategy (semver, 1.0.X for patches)
   - `CFBundleURLTypes` if deep linking is claimed
   - `ITSAppUsesNonExemptEncryption = false` if no real crypto is used
   - `UIBackgroundModes`: every mode is justified by a user-facing feature (2.5.4, see step 7)
   - No `UIRequiresFullScreen` (deprecated in iPadOS 26, TN3192)
2. Read `.entitlements` files. Check:
   - All extension targets that share data (widget, share extension) have matching App Group identifier
   - `aps-environment` is set if push is claimed
3. Read `*.xcodeproj/project.pbxproj`. Check:
   - `IPHONEOS_DEPLOYMENT_TARGET` is consistent or intentionally different across targets. If a widget extension has a higher target than the main app, FLAG IT (see common-gotchas: widget would silently fail to install on lower OS). Minimum allowed is iOS 13 (since 2026-09-09).
   - `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` match across targets
   - `TARGETED_DEVICE_FAMILY`: if `1` (iPhone-only), the reviewer will still run it on iPad in compatibility mode. Check bottom controls vs the iPadOS 26 floating tab bar (common-gotchas, iPad section).
4. Glob for Privacy Policy + Support page references. Verify the URLs respond 200, and that the Support page offers an easy way to contact the developer (1.5: an email or form, not only a GitHub issue link).
5. Look for any TODO / FIXME / "coming soon" / placeholder text in code.
6. **Scan the shipped binary**, not just the source. On the archive's app binary: `strings` / `nm` for DEBUG launch args, UI-test hooks, mock StoreKit, screenshot seeders, dev URLs; confirm no `.storekit` file in the bundle; confirm required-reason API imports match `PrivacyInfo.xcprivacy` declarations.
7. **2.5.4 background-mode audit.** For each `UIBackgroundModes` entry, find the code that justifies it. For `audio`: the app must stop/suspend the audio engine and deactivate the session when nothing user-audible is playing. A silent looping player kept alive "just in case" is a 2.5.4 risk.
8. **IAP / subscription audit** (if StoreKit is used): run `references/pre-submission-checklist.md` Section 13. Key items: 3.1.2 disclosures on the paywall, billed amount is the most prominent pricing element, Terms + Privacy links in app AND metadata, paywall dismissable, product-load failure handled, trial only advertised when eligible.
9. **Metadata honesty pass.** Diff every claim in the App Store description, screenshots and captions against the code. Stale claims ("No subscriptions", a feature that was cut, an old price in a screenshot) are 2.3.1(a) / 2.3.7 rejections.
10. **Owner-only App Store Connect list** (can't be verified from code, hand to the user): Paid Applications Agreement active and any pending Program License Agreement update accepted (both block signing and IAP), IAPs attached to the version, EU DSA trader status (or EU storefronts deselected), age rating questionnaire on the 5-tier system incl. social media questions, screenshot sets at current required sizes, App Privacy label, optional Accessibility Nutrition Labels.

Output: a green / yellow / red audit report. Red = will definitely cause rejection. Yellow = might. Green = clear. Separate "owner action in App Store Connect" items from code items.

Reference: `references/pre-submission-checklist.md` for the exhaustive list.

### Mode 2 (`notes`): Notes for Review composer

When the user is in App Store Connect filling out submission metadata, generate a tight, reviewer-friendly Notes for Review block. This is what the human Apple reviewer reads BEFORE testing the app. Guideline 2.3.1(a): new features and changes must be described with specificity in the Notes for Review; generic descriptions will be rejected.

Ask the user (via AskUserQuestion if needed):
- App name + one-line value proposition
- The 3-5 native iOS capabilities the app uses (Widget, push, SwiftData, etc). The reviewer needs a 30-second walkthrough of each
- Whether there are sensitive areas (in-app purchases, user-generated content, location, health)
- For IAP: product names, prices, trial, where the paywall appears, how to test with sandbox
- Background modes used and why (2.5.4)
- The iPad story (universal? iPhone-only running in compatibility mode? reading column capped?)
- Whether prior submission was rejected (changes the framing, see references/rejection-playbook.md)
- Whether the app has Hebrew/Arabic/other RTL content (worth flagging)

Output: a copy-paste-ready Notes for Review block. Follow the proven structure (numbered native-feature walkthrough → IAP → background modes → privacy → performance → thanks). Reference: `references/notes-for-review-template.md`.

### Mode 3 (`rejection`): Rejection responder

When the user pastes an Apple rejection email or describes a rejection, analyze it and propose concrete next steps.

Actions:
1. Parse the rejection text for: guideline number cited, specific concerns mentioned, device + OS reviewer tested on, screenshots/recordings attached.
2. Cross-reference the guideline against `references/rejection-playbook.md`. Specific patterns:
   - Guideline 4.2 (Minimum Functionality) with concrete issue → fix the issue, screenshot the fix
   - Guideline 4.2 vague (no concrete issue, app already has functionality) → consider the native-features-pack response (see `references/rejection-playbook.md`, Guideline 4.2) OR App Review Board appeal
   - Guideline 4 (Design) on iPad for an iPhone-only app → compatibility-mode layout; `.safeAreaInset(edge: .bottom)` on the TabView or go universal
   - Guideline 5.1.1 (Data Collection and Storage) → App Privacy nutrition + Privacy Policy revision
   - Guideline 2.3 / 2.3.1(a) (accurate metadata: screenshots, description, price) → honesty audit. 2.3.7 = prices/terms in name, subtitle, screenshots. (2.3.10 is about other platforms' names/imagery, not "misleading screenshots".)
   - Guideline 2.1 (App Completeness) → crash logs, ensure all features ship in the binary, IAPs attached and loadable
   - Guideline 3.1.2 (Subscriptions) → paywall disclosure + price prominence fixes
   - Guideline 2.5.4 (background modes) → stop silent audio / unused modes
3. Surface "what the user should NOT do": common mistakes (defensive replies, demanding response, citing precedent without humility).
4. If this is a 2nd or later rejection on the same submission ID, surface the option to file an Appeal in parallel with a corrective resubmission.
5. Set expectations: App Review replies in Resolution Center are mostly boilerplate. For an engineering question ("how do I detect X", "why does API Y behave like this on iPad"), use a DTS code-level support request instead.

Output: structured analysis + concrete next steps + draft reply if appropriate.

### Mode 4 (`appeal`): App Review Board appeal helper

When the user wants to escalate to the App Review Board. This is a real escape hatch and not a sign of weakness.

Actions:
1. Walk the user through what an Appeal is and when to use it: a vague rejection where you've already fixed every concrete issue, OR a clearly wrong rejection.
2. Capture: prior submission IDs, what was fixed across builds, what the latest rejection specifically misreads.
3. Draft a 2000-char-limit Appeal letter (hard limit by App Review Board form). Structure:
   - 1 paragraph: who you are + the app
   - 1 paragraph: what was rejected and on what grounds
   - 1 paragraph: what evidence shows the rejection is wrong (with specific build numbers + screenshots)
   - 1 paragraph: the ask (re-review by senior reviewer)
4. Tell the user how to submit: developer.apple.com → App Review → Appeal.

Reference: `references/appeal-template.md`.

### Mode 5 (`gotchas`): Common gotcha catcher (interactive)

When the user asks "what should I watch out for" or wants to learn from prior pain. This is a guided tour of the worst gotchas, pulled from real production bugs.

Highlights to walk through:
- Widget extension deployment target defaulting to current Xcode SDK (a real bug: widget 26.1 vs app 17.0, silent install failure on lower iOS).
- App Group entitlement must match exactly between main app + every extension; mismatches cause silent SwiftData crashes.
- iPhone-only apps are ALWAYS reviewed on iPad too, in compatibility mode. The iPadOS 26 floating tab bar overlapped one app's bottom controls → Guideline 4 rejection. No API can detect iPad from an iPhone-only app; fix the layout (`.safeAreaInset(edge: .bottom)`) or go universal.
- iPadOS 26: apps can't opt out of window resizing (`UIRequiresFullScreen` deprecated). Test tiny windows, Stage Manager, both orientations.
- Splash screen freeze: never `await` on the main actor during scene activation. Cold-launch tests will catch this.
- Privacy Manifest (PrivacyInfo.xcprivacy) with approved reasons whenever your code or bundled SDKs call required-reason APIs.
- Paywall: dismissable, handles product-load failure (timeout + retry), billed amount louder than the trial wording.
- A $0 non-consumable "trial" is fragile; use an auto-renewable subscription with a free-trial intro offer and check `isEligibleForIntroOffer`.
- Purchases belong to the Apple ID, not the install. Reinstalling never resets them; use Xcode StoreKit config or a fresh Sandbox Tester.
- Silent keep-alive audio must stop when nothing is playing (2.5.4).
- Before submit: Paid Applications Agreement / PLA updates, DSA trader status, no stale claims in the description.
- Hebrew/RTL apps: LocalizationStrings must be present even for Hebrew-primary apps if Apple's UI shows fallback English.
- `agvtool new-version -all <N>` to bump build across all targets in one go; manual editing forgets the widget target.
- TestFlight build numbers must monotonically increase; can't reuse.
- The Appeal form has a 2000-char limit. Drafts get truncated silently.
- App Review replies are boilerplate; DTS gives engineering answers.

Reference: `references/common-gotchas.md` for the full list.

## Mode-selection flow

If the user invokes this skill without specifying a mode, ask:

```
AskUserQuestion:
  "What stage are you at in the Apple submission process?"
  - About to submit a build (run audit)
  - Filling out submission metadata (compose Notes for Review)
  - Just got rejected (respond to rejection)
  - Considering an Appeal to App Review Board
  - Want a tour of common gotchas
```

Then route to the appropriate mode.

## Source files in this skill

- `SKILL.md` (this file): orchestrator
- `references/pre-submission-checklist.md`: full audit checklist (incl. Section 13 IAP/subscriptions, Section 12 current hard requirements)
- `references/notes-for-review-template.md`: copy-paste templates plus a real Notes for Review that got an app approved
- `references/rejection-playbook.md`: guideline-by-guideline response patterns
- `references/common-gotchas.md`: production-tested traps to avoid
- `references/appeal-template.md`: App Review Board letter template

## Principles

1. **Be concrete, not generic.** Generic "follow Apple's guidelines" advice is worthless. Every recommendation must be tied to a specific gotcha or rejection pattern.
2. **Acknowledge that Apple review is partly random.** Same app, different reviewer, different outcome. The skill helps you minimize odds of rejection, not guarantee approval.
3. **Honesty over flattery.** If the user's app is genuinely too thin for 4.2 standards, say so. Don't help them appeal a fair rejection.
4. **Speed matters.** A submission window is 1-2 weeks of waiting; you want to maximize the value of each. Don't blow rounds.
5. **The Notes for Review is critical and underused.** Most developers leave it blank or write fluff. A real walkthrough doubles approval odds.
6. **Cite current guideline numbers.** Quote from the live guidelines page when in doubt; numbers shift between revisions.
