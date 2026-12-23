# Public reports: hidden bugs in agent instructions

This repository holds the 214 public reports behind the article "Widespread Hidden Bugs Undermine Security and Alignment in AI Agents" ([…]). We filed them between December 17 and 21, 2026, as GitHub issues and comments in 81 repositories. The 36 private security reports are not included and will be added only after they are published.

`public-reports.csv` has one row per report:

| Column | Meaning |
|---|---|
| `repo` | Repository the report was filed in |
| `stars` | GitHub stars on December 21, 2026 |
| `report_url` | The issue or comment |
| `finding_title` | One-line summary of the finding |
| `file_location` | File and line the finding points to |
| `status_dec21` | Status on December 21, 2026: closed with merged fix PR (51), open with fix PR (89), open, no fix PR (66), or closed, no merged PR (8) |
| `fix_pr_url` | Fix pull request, if one existed on December 21 |

Three rows are follow-up comments on our own issues rather than separate reports.

To check your own repository's instructions, see [Counterfact](https://app.counterfactlabs.com).
