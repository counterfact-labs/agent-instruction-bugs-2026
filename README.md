# Public reports: hidden bugs in agent instructions

This repository holds the 211 public reports behind the article "Widespread Hidden Bugs Undermine Security and Alignment in AI Agents" ([…]). We filed them between December 17 and 21, 2026, as GitHub issues and comments in 81 repositories. The 36 private security reports are not included and will be added only after they are published.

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

## Method

The 100 repositories came from two lists. The first 10 were an initial batch: openclaw/openclaw, NousResearch/hermes-agent, obra/superpowers, mattpocock/skills, anthropics/skills, addyosmani/agent-skills, wshobson/agents, bytedance/deer-flow, openai/codex, and google-gemini/gemini-cli. The other 90 were the most-starred remaining public GitHub repositories, found with `gh search repos`, whose main content includes agent prompts or skills: skill and subagent collections, coding agents with prompt files, agent frameworks that ship default agent prompts, persona or AGENTS.md collections, and MCP servers that ship prompt templates. We excluded repositories that were archived, had no commit in the previous 90 days, mostly collected other companies' leaked system prompts, were not in English, or forbade AI-generated or automated issues in their CONTRIBUTING or README file.

Counterfact analyzed the first 10 repositories before we filed their reports, the first of which went out on December 17, 2026. It analyzed the other 90 on December 18, and on December 19 we reran 22 targets with Counterfact CLI 0.3.10. Counterfact completed an analysis for 95 of the 100 repositories. We skipped aaif-goose/goose and pbakaus/impeccable because their contribution rules exclude AI-generated issues, and the analyses of zhaoxuya520/reverse-skill, BaaRai/ARTEX, and vxcontrol/pentagi did not complete, mainly because the analysis service was unavailable.

Counterfact reported 635 findings in the 95 repositories. Claude Code, an AI coding agent, checked 631 of them against each repository's source before we drafted any report: it read the cited lines and the text they interact with, reproduced the defect where the result could be computed, and gave each finding a verdict. It confirmed 166 as stated and 335 in a narrower form than Counterfact stated, rejected 76 (12%), and routed 54 as security reports. The other 4 findings are OpenClaw's, and the OpenClaw report in this dataset came from sandbox trials rather than from a Counterfact finding.

Codex, a second AI agent, then audited the draft reports against the source, and it rejected 17 of the 207 drafts from the 90-repository sweep. Verification did not measure how often a real model fails because of these defects. We claim no human verification of the findings or the reports. Each `file_location` is a path from the repository root.

To check your own repository's instructions, see [Counterfact](https://app.counterfactlabs.com).
