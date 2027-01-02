# Public reports: hidden bugs in agent instructions

This repository holds the 211 public reports behind the article "Widespread Hidden Bugs Undermine Security and Alignment in AI Agents" (link added at publication). We filed them between December 17 and 21, 2026, as GitHub issues and comments in 81 repositories. The 36 private security reports are not included and will be added only after they are published.

## Counts

The 100 repositories in the study had 9,847,065 GitHub stars together on December 21, 2026. We reported bugs in the instructions of 86 of them: 81 repositories received at least one public report, which is every repository in this file, and 5 more received only private security reports.

We reported possible security weaknesses in 42 of the 100. In 13 repositories we filed 14 public security reports, marked `security` = `yes` in this file. In 29 other repositories we filed 36 private security reports, which appear here only as counts until maintainers have had time to fix them. Every security report says that no exploit was attempted.

By January 2, 2027, maintainers had merged fixes in 39 of the 81 repositories where we reported publicly. That count is the number of repositories with at least one `merged` value in `fix_pr_state_jan02`, which covers every pull request in `fix_pr_url_jan02`: the ones listed on December 21 and the fix pull requests we found later. The December columns cover only the pull requests listed in `fix_pr_url` on December 21, and they give 32 repositories with a merged fix on December 27 and 25 on December 21. Counted the same way, the January 2 figure would be 34.

`public-reports.csv` has one row per report:

| Column | Meaning |
|---|---|
| `repo` | Repository the report was filed in |
| `stars` | GitHub stars on December 21, 2026 |
| `report_url` | The issue or comment |
| `finding_title` | One-line summary of the finding |
| `file_location` | File and line the finding points to |
| `status_dec21` | Status on December 21, 2026: closed with merged fix PR (49), open with fix PR (89), open, no fix PR (66), or closed, no merged PR (7) |
| `fix_pr_url` | Fix pull request, if one existed on December 21 |
| `fix_pr_state_dec21` | State of each fix pull request on December 21, 2026 (open or merged), in the same order as `fix_pr_url` |
| `security` | `yes` for the 14 public security reports, `no` for the other 197 |
| `status_dec27` | Status on December 27, 2026, with the same four values as `status_dec21`: closed with merged fix PR (62), open with fix PR (63), open, no fix PR (69), or closed, no merged PR (17) |
| `fix_pr_state_dec27` | State of each pull request in `fix_pr_url` on December 27, 2026 (open, merged, or closed without merging), in the same order |
| `status_jan02` | Status on January 2, 2027, with the same four values, computed from `fix_pr_url_jan02`: closed with merged fix PR (78), open with fix PR (81), open, no fix PR (36), or closed, no merged PR (16) |
| `fix_pr_url_jan02` | Every pull request in `fix_pr_url`, plus fix pull requests found later: 57 pull requests, added 62 times across 56 rows, because one pull request can fix several reports (see below) |
| `fix_pr_state_jan02` | State of each pull request in `fix_pr_url_jan02` on January 2, 2027 (open, merged, or closed without merging), in the same order |

Pull request states in `fix_pr_state_dec27` were read at 22:09 UTC on December 27, 2026, and issue states for `status_dec27` at 23:56 UTC the same day. Pull request and issue states for the January 2 columns were both read at 01:24 UTC on January 2, 2027. At each snapshot, a pull request that is closed without merging is recorded as `closed` in that date's PR-state column and does not count as a fix PR in that date's status column.

A pull request was added to `fix_pr_url_jan02` when GitHub links it to the report, it is in the same repository, it was opened on or after December 17, 2026, it is not an automated release pull request, and it either uses a closing keyword for the report's issue or is one of 11 report and pull request pairs that an additional review found to fix the reported problem. Those pairs are langflow-ai/langflow #17212 and #17262, zhayujie/CowAgent #4440 and #4684, alirezarezvani/claude-skills #1225 and #1242, mvanhorn/last30days-skill #1928 and #1934, garrytan/gstack #5622 and #5968, tt-a1i/archify #1934 and #2048, obra/superpowers #2817 and #2828, garrytan/gstack #5654 with #5878 and #5990, coreyhaines31/marketingskills #1227 and #1310, and emilkowalski/skills #74 and #78. We opened two of the added pull requests ourselves, virgiliojr94/book-to-skill #446 and ayghri/i-have-adhd #342; a maintainer merged the first.

## Method

The 100 repositories came from two lists. The first 10 were an initial batch: openclaw/openclaw, NousResearch/hermes-agent, obra/superpowers, mattpocock/skills, anthropics/skills, addyosmani/agent-skills, wshobson/agents, bytedance/deer-flow, openai/codex, and google-gemini/gemini-cli. The other 90 were the most-starred remaining public GitHub repositories, found with `gh search repos`, whose main content includes agent prompts or skills: skill and subagent collections, coding agents with prompt files, agent frameworks that ship default agent prompts, persona or AGENTS.md collections, and MCP servers that ship prompt templates. We excluded repositories that were archived, had no commit in the previous 90 days, mostly collected other companies' leaked system prompts, were not in English, or forbade AI-generated or automated issues in their CONTRIBUTING or README file.

Counterfact analyzed the first 10 repositories before we filed their reports, the first of which went out on December 17, 2026. It analyzed the other 90 on December 18, and on December 19 we reran 22 targets with Counterfact CLI 0.3.10. Counterfact completed an analysis for 95 of the 100 repositories. We skipped aaif-goose/goose and pbakaus/impeccable because their contribution rules exclude AI-generated issues, and the analyses of zhaoxuya520/reverse-skill, BaaRai/ARTEX, and vxcontrol/pentagi did not complete, mainly because the analysis service was unavailable.

Counterfact reported 635 findings in the 95 repositories. Claude Code, an AI coding agent, checked 631 of them against each repository's source before we drafted any report: it read the cited lines and the text they interact with, reproduced the defect where the result could be computed, and gave each finding a verdict. It confirmed 166 as stated and 335 in a narrower form than Counterfact stated, rejected 76 (12%), and routed 54 as security reports. The other 4 findings are OpenClaw's, and the OpenClaw report in this dataset came from sandbox trials rather than from a Counterfact finding.

Codex, a second AI agent, then audited the draft reports against the source, and it rejected 17 of the 207 drafts from the 90-repository sweep. Verification did not measure how often a real model fails because of these defects. We claim no human verification of the findings or the reports. Each `file_location` is a path from the repository root.

To check your own repository's instructions, see [Counterfact](https://app.counterfactlabs.com).
