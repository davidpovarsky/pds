# PDS · אריזת שרת

<!-- code-atlas-live-sync-20261221 -->
## קטלוג חי לענף הנוכחי (`main`)

- **מאגר:** `davidpovarsky/pds` · **ענף:** `main` · **בסיס מסונכרן:** `8056ef0a4091` · **תאריך סנכרון:** `2026-12-21`
- **סה״כ נתיבים במעקב (אחרי ניקיון):** `40` · **תיקיות קוד:** `4`
- **קבצי הקטלוג החי:** [תיקיות מימוש](.github/code-atlas/current/MODULES.md) · [עץ מלא](.github/code-atlas/current/TREE.txt) · [מפתח נתיבים](.github/code-atlas/current/paths.tsv) · [הצהרות קוד](.github/code-atlas/current/symbols.tsv)
- **כללי נקיות וראיות:** [`EVIDENCE_ARCHIVE.md`](EVIDENCE_ARCHIVE.md) · [`.github/workflows/evidence-hygiene-guard.yml`](.github/workflows/evidence-hygiene-guard.yml)

### עץ ברמה העליונה (main)

```text
  .github/  (4)
  .gitignore
  ACCOUNT_MIGRATION.md
  AGENTS.md
  CLAUDE.md
  CODE_ATLAS.md
  Dockerfile
  EVIDENCE_ARCHIVE.md
  LICENSE-APACHE.txt
  LICENSE-MIT.txt
  LICENSE.txt
  PROJECT_BOARD.md
  PUBLISH.md
  README.md
  assets/  (2)
  compose.yaml
  installer.sh
  monitoring/  (8)
  pdsadmin/  (5)
  pdsadmin.sh
  sample.env
  scripts/  (1)
  service/  (3)
```

### התפלגות נתיבים (main)

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| תיעוד | 12 | `ACCOUNT_MIGRATION.md` · `AGENTS.md` |
| בנייה וכלים | 11 | `.github/dependabot.yml` · `.github/workflows/build-and-push-ghcr.yaml` |
| מימוש | 8 | `installer.sh` · `pdsadmin.sh` |
| משאבים ונכסים | 7 | `.gitignore` · `Dockerfile` |
| מסכים וממשק | 1 | `monitoring/dashboards/pds-overview.json` |
| שירותים וליבה | 1 | `service/index.ts` |
<!-- /code-atlas-live-sync-20261221 -->

[תיקיות מימוש](.github/code-atlas/MODULES.md) · [עץ מלא](.github/code-atlas/TREE.txt) · [מפתח נתיבים](.github/code-atlas/paths.tsv) · [הצהרות נבחרות](.github/code-atlas/symbols.tsv)

**בחירת גרסה** · המדריך להלן מתייחס לענף ברירת המחדל `main`. לפני עריכה השוו את ענף העבודה ואת מזהה הגרסה. המפה מתעדת את מבנה הפרויקט ואינה מעניקה הרשאות כתיבה.

**davidpovarsky/pds** · [עץ הגרסה](https://github.com/davidpovarsky/pds/tree/873ed43765a993558078b260dc3cd1df4ecd329b/) · 36 נתיבים

`main` · `873ed43765a993558078b260dc3cd1df4ecd329b`

מקור ההשוואה — [bluesky-social/pds](https://github.com/bluesky-social/pds/tree/bd7e82a70ec9042a962256d83493fd294fc76726) · bd7e82a70ec9042a962256d83493fd294fc76726

## משימה לדוגמה · תיעוד הגדרה של סביבת פיתוח

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| תיעוד | [`README.md`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/README.md) | ↩  | נתיב משותף שהשתנה |
| הרכבת שירותים | [`compose.yaml`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/compose.yaml) | ↩  | נתיב משותף שהשתנה |
| כניסת התהליך | [`service/index.ts`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/service/index.ts) | ↩ [getEnv](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/service/index.ts#L66) | נתיב משותף שהשתנה |

קוד הליבה נמצא בחבילת packages/pds במאגר atproto. בדקו תחביר ותצורה בדוגמה מקומית. אל תשמרו ערכי סביבה אמיתיים בתיעוד.

## איפה משלבים שינוי

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| אריזה | [`Dockerfile`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/Dockerfile) | ↩  | נתיב משותף שהשתנה |
| תצפית | [`monitoring`](https://github.com/davidpovarsky/pds/tree/873ed43765a993558078b260dc3cd1df4ecd329b/monitoring) | [`monitoring/README.md`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/monitoring/README.md)  | זהה למקור |
| כלי מנהל | [`pdsadmin`](https://github.com/davidpovarsky/pds/tree/873ed43765a993558078b260dc3cd1df4ecd329b/pdsadmin) | [`pdsadmin/help.sh`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/pdsadmin/help.sh)  | זהה למקור |

הטבלה מתארת סדר בדיקה מומלץ. הדוגמאות בתיקיות הן נקודות עיון. התאימו את השינוי למחלקה או לממשק הקיימים לאחר בדיקת הקריאות והבעלות.

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים. קראו את הוראות המאגר והוראות התיקיות החלות על הקובץ. [`AGENTS.md`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/AGENTS.md)
2. השוו את שורות היעד למקור ולהיסטוריה. שמרו את קוד המקור ואת החוזים הקיימים. הרחבה מקומית שייכת לשכבת הפורק. נתיב חדש או שונה אינו הוכחת בעלות.
3. ודאו שהקובץ נכלל ביעד, בחבילה או ברישום הנכון. [`compose.yaml`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/compose.yaml) · [`service/package.json`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/service/package.json) · [`monitoring/compose.yaml`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/monitoring/compose.yaml)
4. התחילו בבדיקה הקרובה לפעולה, שחזרו את המקרה המקורי והוסיפו מקרה גבול. לא זוהה קובץ בדיקה ייעודי לפי שמות. בדקו הוראות במאגר ובצרכן.
5. ודאו שההפרש כולל רק את השינוי שלכם. תעדו גרסה, קבצים ובדיקות בפועל.

```sh
git status --short --branch
git rev-parse HEAD
git log -5 --oneline -- "README.md"
git diff --check
```

## עץ ברמה העליונה

```text
  .github/  (3)
  AGENTS.md
  assets/  (2)
  compose.yaml
  monitoring/  (8)
  pdsadmin/  (5)
  scripts/  (1)
  service/  (3)
```

## אינדקס לפי שמות ונתיבים

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| בנייה וכלים | 18 | [`pdsadmin.sh`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/pdsadmin.sh) · [`compose.yaml`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/compose.yaml) |
| שירותים וגישור | 1 | [`service/index.ts`](https://github.com/davidpovarsky/pds/blob/873ed43765a993558078b260dc3cd1df4ecd329b/service/index.ts) |

העץ משקף את גרסת המקור שלפני הוספת המדריך. הסיווג האוטומטי הוא כלי איתור. סימוני ההצהרות נלקחו מסריקה טקסטואלית של קובצי מפתח לפי מזהה Git. היקף הבדיקות במדריך הוא המלצה בלבד.
