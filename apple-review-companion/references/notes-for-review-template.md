# Notes for Review Templates

The "Notes for Review" field in App Store Connect is the single highest-leverage piece of metadata in a submission. A real walkthrough doubles the odds the reviewer understands the app's intent within their first 30 seconds. Yet most developers leave it blank or write fluff like "Thanks for reviewing!"

It's also a rule, not just a courtesy. Guideline 2.3.1(a) (verified 2026-10-24 against guidelines "Last Updated: October 16, 2026"): "All new features, functionality, and product changes must be described with specificity in the Notes for Review section of App Store Connect (generic descriptions will be rejected)."

This file holds three proven templates with notes on when to use each, plus add-on blocks for IAP, background modes and iPad.

## Template 1: The Reviewer Walkthrough (use after first rejection or any time native features are central)

This is the template that finally got a news-digest app approved after 4 rejections under Guideline 4.2 Minimum Functionality. The structure is: one-line value prop → numbered 30-second walkthrough → privacy line → performance line → thanks.

```
[App name] is a [one-line value proposition that emphasizes the
NATIVE iOS experience, not the content].

Per your prior feedback, this build adds [N] substantial native
iOS capabilities. The framework each uses is noted in parentheses
so the reviewer can locate the symbols in the binary.

1. [CAPABILITY NAME ALL CAPS] ([iOS framework, e.g. WidgetKit + SwiftData])
   [3-5 line walkthrough: exactly what the reviewer should tap,
   in what order, and what they should see. Include device gestures
   like "long-press the Home Screen, tap +" so an iPad-only reviewer
   can navigate.]

2. [SECOND CAPABILITY] (framework)
   [walkthrough]

3. [THIRD CAPABILITY] (framework)
   [walkthrough]

4. [FOURTH CAPABILITY] (framework)
   [walkthrough]

Tested on iPad Air. [Any iPad-specific layout choice with reasoning.
e.g. "The reading column is intentionally capped at 520pt to match
an iPhone Pro Max width; the cream background extends edge to edge
on iPad. This is a deliberate editorial decision matching the
broadsheet design language, not stretched iPhone UI."]

Privacy: no third-party analytics SDKs, no advertising SDKs, no
tracking. [Exactly what data, if any, is stored on your backend
and what for]. Full policy: [link]

Performance: [one specific concrete fact about response time,
backend warmth, or load behavior; it kills the "the app is slow"
suspicion before it forms].

Thank you,
[Your name]
```

### Why each line is there

- **"Per your prior feedback"**: references their earlier rejection without being defensive. Signals you took it seriously without arguing.
- **Framework names in parentheses**: tells the reviewer "this is real native iOS, not a web wrapper." They can verify in the binary.
- **Numbered walkthroughs**: reviewers test in a hurry. Make it impossible to miss a feature.
- **"Tested on iPad Air"**: Apple reviewers love iPad. State the iPad story explicitly.
- **Privacy line**: kills 5.1.1 questions before they arise.
- **Performance line**: kills 2.5 questions about slowness.

## Template 2: Clean First Submission (no prior rejection)

Lighter than Template 1. Don't open with "per your prior feedback" since there isn't one. But still: walkthrough, privacy, performance.

```
[App name] is a [one-line value proposition].

A reviewer can verify the app's core flow in roughly 30 seconds:

1. [Primary flow walkthrough]
2. [Secondary flow walkthrough]
3. [Any unique native capability worth surfacing]

Privacy: [no analytics / minimal data / specifics]. Full policy: [link]

Performance: [one concrete fact]

[Optional one-line about anything sensitive, e.g. "Hebrew is the
primary content language. The UI labels are also in Hebrew."]

Thank you,
[Your name]
```

## Template 3: Bug-Fix Update (1.0.1, 1.0.2, etc)

Very short. The reviewer doesn't re-test the whole app for a bug-fix update; they want to know what changed and that you didn't sneak in a feature.

```
This update contains bug fixes and visual polish. No new features.

Changes:
- [Concise bullet 1]
- [Concise bullet 2]
- [Concise bullet 3]

No new permissions requested. No new SDKs added. No backend changes
affecting privacy or data flow.

Thank you,
[Your name]
```

## Add-on blocks (paste into any template when relevant)

### In-app purchase / subscription

```
No account or login. Free: [what works without paying].

Paid ([Pro name]): [features]. Options, both on the paywall:
- [Subscription display name]: auto-renewable, [price]/[period],
  [N]-day free trial for new subscribers.
- [Lifetime display name]: [price] one-time (non-consumable).
The paywall appears [when/where] and is closable with X.
Restore Purchases is on the paywall and in Settings. Manage
Subscription appears in Settings while subscribed. Terms of Use
and Privacy Policy links are at the bottom of the paywall.

How to test: [exact taps] with the sandbox account. [What the
reviewer should see after purchase].
```

### Background modes (2.5.4)

```
Background audio: the app plays [audible thing] while the device
is locked or the app is in the background ([why users need it]).
When nothing is playing, the app releases the audio session and
suspends.
```

### iPad

```
iPad: [native universal layout: what differs in landscape / regular
width] OR [iPhone app; bottom controls use safe-area insets so they
stay clear of the iPadOS tab bar in compatibility mode]. Tested on
[device], iPadOS [version], incl. resizable windows. [Features that
are iPhone-only, e.g. Live Activity].
```

## Anti-patterns: never do these

- **"Thanks for reviewing our app!"** alone: wastes the field. The reviewer doesn't need thanks; they need orientation.
- **Marketing copy**: "Our revolutionary app changes how people read news!" The reviewer is not a customer. Concrete + technical.
- **Demanding tone**: "This is clearly compliant with 4.2, please approve quickly." Even when you're right, this loses you reviewers.
- **Pasting your value proposition for the user**: the reviewer is not your user. They speak Apple framework names.
- **Bullet lists with no walkthrough**: "We have widgets and offline mode and push notifications." OK, but how does the reviewer SEE them? Walkthroughs only.
- **Apologies for prior rejections**: even if you screwed up. The reviewer doesn't care about your feelings; they care about whether this build clears the bar.
- **Long backstory**: "We started this project 2 years ago and..." Cut. The reviewer has 5 minutes per app.

## A real Notes for Review that got approved (anonymized)

This is the actual text from build 21 of that news-digest app, with the app name and links replaced by placeholders. Use it as a format reference if the template above is too abstract.

```
Per your prior feedback, this build adds four substantial native
iOS capabilities. The framework each uses is noted in parentheses
so the reviewer can locate the symbols in the binary.

1. WIDGETKIT EXTENSION (WidgetKit + SwiftData via App Group)
   Long-press the Home Screen, tap "+", search for "[App Name]"
   (in either language), and add the widget. The Lock Screen rectangular widget
   and the small + medium Home Screen widgets show the lead
   headline of the current edition. Tapping the widget deep-links
   into the app via a custom URL scheme.

2. SWIFTDATA OFFLINE CACHE (SwiftData @Model + ModelContainer)
   Open the app once with network. Then enable Airplane Mode and
   force-quit the app. Re-open it. The cached edition loads
   instantly from local storage with no network call. An "Updated
   at HH:mm" indicator (in Hebrew) appears above the feed if the cached
   content is older than 3 hours.

3. NATIVE SHARE SHEET (SwiftUI ShareLink)
   Tap any story to expand it inline. Tap the share icon at the
   bottom of the expanded view. The native iOS share sheet
   appears with the headline, summary, named sources, and a link.

4. PER-EDITION NOTIFICATION CONTROL (UNUserNotificationCenter
   willPresent delegate)
   Tap the gear icon at the top of the feed, beside the
   morning/noon/evening greeting. Mute a specific edition. APNs
   payloads for the muted edition are received by the device and
   suppressed at the willPresent gate before the OS surfaces
   them, with no server-side change required.

Tested on iPad Air. The reading column is intentionally capped at
520pt to match an iPhone Pro Max width; the cream background
extends edge to edge on iPad. This is a deliberate editorial
decision matching the broadsheet design language, not stretched
iPhone UI.

Privacy: no third-party analytics SDKs, no advertising SDKs, no
tracking. The only user data stored on our backend is a device
APNs token, used solely to deliver the three daily push
notifications. Full policy:
[Privacy Policy URL]

Performance: the backend runs a 5-minute keep-warm cron, so the
digest endpoint responds sub-second from external clients even
24+ hours after deploy.

Thank you,
[Your name]
```

## When the composer asks for input

If invoked in `notes` mode, ask these questions in this order:

1. **App name + one-line value proposition**: what is it, what does it do?
2. **Native iOS capabilities used**: list framework names (Widget, SwiftData, push, ShareLink, etc)
3. **Per capability: walkthrough description**: what does the reviewer tap to see it?
4. **iPad story**: universal? iPhone-only? Reading column capped? Anything to disclose?
5. **IAP**: products, prices, trial, where the paywall shows, how to test with sandbox
6. **Background modes**: which, and the user-facing reason for each
7. **Privacy**: what data, if any, is stored, and what for?
8. **Performance**: anything specific worth flagging?
9. **Prior rejection?** If yes, what guideline, and what specifically did this build address?
10. **Language**: English-primary, Hebrew-primary, both?

Then assemble using Template 1 (if prior rejection) or Template 2 (first submission) or Template 3 (bug fix), plus the add-on blocks that apply.
