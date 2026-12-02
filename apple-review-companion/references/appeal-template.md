# App Review Board Appeal Template

The App Review Board exists for cases where the standard review process has produced a wrong outcome that further resubmission won't fix. It's a real escape hatch and not a sign of failure. Use it when you've already fixed every concrete issue and the rejection is now vague, contradictory, or simply incorrect.

## When to file an Appeal

File when ANY of these is true:
- You've fixed all concrete issues from prior rejections and the latest rejection is vague ("4.2 Minimum Functionality" with no specifics, after every specific had been addressed)
- The rejection cites an issue you can prove doesn't apply (e.g. reviewer flagged a feature you removed two builds ago)
- The reviewer's tested behavior is inconsistent with the binary you uploaded (e.g. they describe a crash but your TestFlight has zero crashes from the same build on the same device)
- You believe the reviewer applied a guideline that doesn't fit the app's category (e.g. citing 3.1.1 for an app with no In-App Purchase)

DON'T file when:
- The rejection has a concrete issue you can fix in code. Fix and resubmit
- The reviewer is asking for something reasonable that you don't want to do. You're losing the argument; just decide whether to comply
- You think your app is better than the guideline allows. Appeals are not for re-arguing policy

## The mechanics

- **Where:** developer.apple.com → App Review → Appeals (or via the Resolution Center link in your rejection email)
- **Character limit:** 2000 characters. Strict. Drafts get truncated silently if you exceed.
- **Decision body:** the App Review Board (a separate team from front-line reviewers)
- **Timeline:** anecdotally 1-4 weeks. Some appeals never receive a decision and the app gets approved separately when you resubmit through normal channels.
- **In parallel:** you can, and should, keep submitting normal builds while the Appeal is pending. The decision on one doesn't block the other.

## Template

```
We respectfully appeal the rejection of [App Name] (Submission ID:
[ID]) under Guideline [X.Y.Z] [Guideline Title].

About our app: [App Name] is [one-line value proposition]. It is
built for [target audience] and provides [core functionality]
through [N] native iOS surfaces: [list framework names].

The rejection we are appealing: On [date], the reviewer cited
Guideline [X.Y.Z], stating: "[paste reviewer's verbatim wording,
shortened if needed; quote the actual line]." This was the [N]th
rejection on this submission ID; prior rejections cited [list
prior guidelines briefly], all of which were addressed in
subsequent builds: build [N] addressed [X] via [Y], build [N+1]
addressed [X2] via [Y2], etc.

Why we believe this rejection is incorrect: [3-5 specific facts].
Each fact should be verifiable from the binary or from public
information. Examples:
- The app provides [N specific native iOS capabilities], each of
  which cannot exist in a web wrapper: [list frameworks].
- The reviewer tested on [device]. The same build runs on
  [N TestFlight devices] with [behavior X verified]. We have
  attached [screenshots / video / TestFlight crash logs] as
  evidence.
- The rejection wording suggests [behavior X]; the binary
  demonstrably does [behavior Y]. See [screenshot 1].

Our request: We ask that the App Review Board re-review build [N]
on the same device specified in the rejection ([device]). We will
make ourselves available to clarify any aspect of the app in
real-time if it would expedite the review.

Thank you for your time.

[Your name]
[Developer Team ID]
[Contact email]
```

## Tone rules

- **Respectful, not deferential.** "We respectfully appeal" not "We humbly beg for reconsideration."
- **Concrete, not abstract.** Every claim must be verifiable from the binary or from a screenshot.
- **No grievance recitation.** Don't catalog every prior rejection's emotional cost. Stick to facts.
- **No comparisons to other apps.** "But TikTok does it" is not a winning argument.
- **No threats.** "We will go public if you don't approve" loses you the Appeal automatically.
- **Language note:** write the Appeal in English. Don't include lines in your app's language (Hebrew, Arabic, Japanese, etc.) even if the app is primarily in that language.

## A real Appeal letter (anonymized, for reference)

This is a real Appeal for a non-English news-digest app, with identifying details replaced by placeholders. It was filed in parallel with a resubmission that added a pack of native features. Apple approved that next build (21) separately before the Appeal ever received a decision.

```
We respectfully appeal the rejection of [App Name] (Submission ID:
[Submission ID]) under Guideline 4.2
Minimum Functionality.

About our app: [App Name] is a Hebrew-language daily news digest. It
delivers three short editions per day (morning, noon, evening),
each containing 10 to 15 news items verified across multiple
local sources. The app is positioned against the
high-frequency, opinion-loaded sites that dominate local news
consumption: quiet, editorial, anti-doomscroll.

The rejection we are appealing: On 2026-05-25, the reviewer cited
Guideline 4.2, stating the app provides "limited features and
functionality" and that "the experience is similar to a mobile
browsing experience." This was the 4th rejection on this
submission ID; prior rejections cited concrete issues which were
all addressed across builds 13-20: iPad rendering (build 15),
splash freeze (build 17), network unresponsiveness (build 19, via
backend keep-warm + hosting migration). The 4th rejection cites no
specific concrete issue.

Why we believe this rejection is incorrect: The app provides
substantial native iOS surface area that cannot exist in a web
wrapper:

- SwiftUI-native feed with broadsheet typography, RTL layout, and
  inline expansion via a Button + ButtonStyle press response,
  not HTML scroll behavior.
- APNs push notifications for every edition, with Hebrew copy and
  per-edition client-side filtering via the
  UNUserNotificationCenter willPresent delegate.
- A native "report an error" feedback form integrated with the
  backend.
- Backend keep-warm verified at sub-second response after 24+
  hours of idle (hosting health checks).

The 4.2 finding is not consistent with these native capabilities.
We have attached screenshots demonstrating each.

Our request: We ask the App Review Board to re-review build 20 on
iPad Air 5th generation. We will make ourselves available to
clarify any aspect of the app in real-time.

Thank you for your time.

[Your name]
Apple Developer Team ID: [Team ID]
```

## After filing

- You will receive an automated confirmation email within minutes.
- You can continue submitting new builds through the normal channel during the Appeal.
- If you receive a decision: usually a short email saying "approved" or "the original decision stands."
- If you receive no decision and the app gets approved separately through resubmission, the Appeal becomes moot and you can close it via the Resolution Center.
