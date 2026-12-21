# pds · מפת קוד וקטלוג מאגר

<!-- code-atlas-live-sync-20261221 -->
## קטלוג חי לענף הנוכחי (`codex/torah-social-runtime-repair`)

- **מאגר:** `davidpovarsky/pds` · **ענף:** `codex/torah-social-runtime-repair` · **בסיס מסונכרן:** `02429f4f0f0f` · **תאריך סנכרון:** `2026-12-21`
- **סה״כ נתיבים במעקב (אחרי ניקיון):** `53` · **תיקיות קוד:** `5`
- **קבצי הקטלוג החי:** [תיקיות מימוש](.github/code-atlas/current/MODULES.md) · [עץ מלא](.github/code-atlas/current/TREE.txt) · [מפתח נתיבים](.github/code-atlas/current/paths.tsv) · [הצהרות קוד](.github/code-atlas/current/symbols.tsv)
- **כללי נקיות וראיות:** [`EVIDENCE_ARCHIVE.md`](EVIDENCE_ARCHIVE.md) · [`.github/workflows/evidence-hygiene-guard.yml`](.github/workflows/evidence-hygiene-guard.yml)

### עץ ברמה העליונה (codex/torah-social-runtime-repair)

```text
  .github/  (5)
  .gitignore
  ACCOUNT_MIGRATION.md
  AGENTS.md
  CLAUDE.md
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
  torah-social/  (13)
```

### התפלגות נתיבים (codex/torah-social-runtime-repair)

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| מימוש | 18 | `installer.sh` · `pdsadmin.sh` |
| בנייה וכלים | 12 | `.github/dependabot.yml` · `.github/workflows/build-and-push-ghcr.yaml` |
| תיעוד | 12 | `ACCOUNT_MIGRATION.md` · `AGENTS.md` |
| משאבים ונכסים | 7 | `.gitignore` · `Dockerfile` |
| מסכים וממשק | 3 | `monitoring/dashboards/pds-overview.json` · `torah-social/install-appview.sh` |
| שירותים וליבה | 1 | `service/index.ts` |
<!-- /code-atlas-live-sync-20261221 -->

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים (`git status --short --branch` ו־`git rev-parse HEAD`).
2. קראו את `AGENTS.md` / `CLAUDE.md` ואת `EVIDENCE_ARCHIVE.md` לפני הוספת קבצים.
3. שמרו על הפרדת Upstream/Downstream; אל תשמרו ראיות, לוגים או `.xcresult` בתוך המאגר (שמרו תחת `/mnt/development/projects/agent-evidence/pds/` או `.reports/`).
4. ודאו שכל קובץ קוד חדש רשום ב־`Package.swift` / `.xcodeproj` / מניפסט הבנייה המתאים.
