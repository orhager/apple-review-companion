# Apple Review Companion

[English below](#english)

## בעברית

סקיל ל-Claude Code שעוזר להעביר אפליקציות iOS את הביקורת של Apple ב-App Store. בלי תיאוריות, רק מה שבאמת עבד (ומה שבאמת נפל).

**מי בנה את זה?** אני אור, מוזיקאי ובמאי שבונה אפליקציות iOS עם AI בלי רקע בתכנות. הערוץ שלי ביוטיוב: Émilion Caméléon.

הסרטון: [קישור לסרטון ביוטיוב יתווסף כאן]

**מאיפה זה בא?** האפליקציה שלי Nili (אפליקציית חדשות) נדחתה ארבע פעמים: "לא מספיק אפליקציה" (Guideline 4.2), תצוגה שבורה באייפד, מסך שנתקע כי השרת ישן, פיד ריק, ודחייה אחת שפשוט חזרה על הקודמת. בסוף היא אושרה, אחרי שהוספתי וידג'ט למסך הבית, מצב אופליין, הגדרות מהדורות, שיתוף, והערות מפורטות לבודק. היו גם לקחים מאפליקציה נוספת שלי, Paradudle: דחייה על תאימות לאייפד, והשקה מחדש עם מנויים. כל זה ישב לי בראש, אז הכנסתי את זה לסקיל.

### מה הוא עושה

- **בדיקה לפני הגשה:** עובר על הפרויקט ומסמן מה ייפול בביקורת (אדום), מה אולי (צהוב), ומה בסדר (ירוק).
- **הערות לבודק (Notes for Review):** כותב לך טקסט מוכן להדבקה, שמסביר לבודק בדיוק מה ללחוץ ומה לראות.
- **קיבלת דחייה?** מפרק את המייל של Apple, מסביר מה הם באמת רוצים, ומציע תיקון ותשובה.
- **ערעור (App Review Board):** עוזר להחליט אם בכלל שווה לערער, וכותב מכתב בתוך מגבלת 2000 התווים.
- **מלכודות נפוצות:** סיור במוקשים שעולים דחייה או פיצ'ר שנשבר בשקט (וידג'ט שלא מופיע, אייפד, מנויים, פרטיות ועוד).

### התקנה ל-Claude Code

מעתיקים את התיקייה `apple-review-companion` לתוך `~/.claude/skills/` (לכל הפרויקטים) או לתוך `.claude/skills/` של פרויקט מסוים:

```bash
git clone https://github.com/orhager/apple-review-companion.git && mkdir -p ~/.claude/skills && cp -R apple-review-companion/apple-review-companion ~/.claude/skills/
```

פותחים סשן חדש של Claude Code. הסקיל נדלק לבד כשמדברים על הגשה ל-App Store, או שקוראים לו ישירות עם `/apple-review-companion`.

### עם AI אחר (ChatGPT, Gemini, Cursor, Codex)

מדביקים את התוכן של `SKILL.md` בתור הוראות (Custom Instructions, Project, Gem, או Rules), ומצרפים את הקבצים מתיקיית `references`. משם עובדים כרגיל.

### חשוב לדעת

אין לי שום קשר ל-Apple. הכללים שלהם משתנים כמה פעמים בשנה, אז תמיד כדאי לבדוק מול ה-App Review Guidelines העדכניים לפני שסומכים על תאריך או מספר. הסקיל מעלה את הסיכויים, הוא לא מבטיח אישור.

---

<a id="english"></a>

## English

A Claude Code skill that helps you get iOS apps through Apple's App Store review. Concrete and opinionated, built from real rejections and the fixes that got the apps approved.

**Who made it?** Or, a musician and director who builds iOS apps with AI and no coding background. YouTube channel: Émilion Caméléon.

Video: [YouTube video link goes here]

**Where it comes from.** Or's news app Nili was rejected four times: Guideline 4.2 ("not app-like enough"), a broken iPad layout, a frozen screen while waiting for a sleeping server, an empty feed, and one copy-paste repeat rejection. It was approved after adding a home-screen widget, offline mode, edition settings, sharing, and detailed Notes for Review. More lessons came from another of his apps, Paradudle: an iPad-compatibility rejection and a relaunch with subscriptions. The skill files themselves are written generically, so they work for any app.

### What it does

- **Pre-submission audit:** checks your project for common rejection causes and reports red (will be rejected), yellow (might be), green (clear), plus a list of App Store Connect items only you can check.
- **Notes for Review composer:** writes a copy-paste walkthrough that tells the reviewer exactly what to tap and what they should see.
- **Rejection responder:** parses Apple's rejection text, maps it to the guideline, and proposes a concrete fix and a reply.
- **App Review Board appeal helper:** helps decide whether an appeal makes sense and drafts a letter within the 2000-character limit.
- **Common gotchas:** a guided tour of traps that cost a review round or silently break a feature (widgets, iPad compatibility mode, subscriptions, privacy manifests, background modes, and more).

### Install for Claude Code

Copy the `apple-review-companion` folder into `~/.claude/skills/` (all projects) or into a project's `.claude/skills/` folder:

```bash
git clone https://github.com/orhager/apple-review-companion.git && mkdir -p ~/.claude/skills && cp -R apple-review-companion/apple-review-companion ~/.claude/skills/
```

Start a new Claude Code session. The skill activates on its own when you talk about App Store submission, or you can call it directly with `/apple-review-companion`.

### Using it with other AIs (ChatGPT, Gemini, Cursor, Codex)

Paste the contents of `SKILL.md` as instructions (Custom Instructions, a Project, a Gem, or Rules) and attach the files from the `references` folder. Then work as usual.

### Disclaimer

Not affiliated with or endorsed by Apple. Apple's guidelines and requirements change several times a year, so check the current App Review Guidelines before relying on any date, size, or rule in this skill. It improves your odds; it does not guarantee approval.

### License

MIT. See [LICENSE](LICENSE).
