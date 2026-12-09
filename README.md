# Sheet Sign-off

Sheet Sign-off is an Atlassian Forge app for Jira. It checks the formulas in the `.xlsx` spreadsheet attached to an approval work item (a budget, a vendor quote, an expense report). It shows each critical problem with its cell address, the current formula and a suggested fix. It can also block the approval transition until the problems are fixed.

This repository holds the public documents for the app: support, privacy policy and terms. It is an entry in Atlassian Codegeist 2026.

## What it does

- **Sheet check panel** on a work item: a verdict ("Not safe to approve yet" or "OK to approve"), a risk score from 0 to 100, and a table of findings. Each finding shows the cell, the problem, the current formula and the suggested fix.
- **What changed** between two versions of the same spreadsheet: formulas that were overwritten, ranges that got smaller, new broken references.
- **Create fix task**: adds a sub-task that lists the critical cells and their fixes.
- **Sheet health** project page: every spreadsheet in the project, grouped by work item, riskiest first.
- **Workflow validator** (optional, added by a Jira admin): blocks a transition while the newest spreadsheet on the work item has critical problems.
- **Rovo agent and tools**: ask "Is FIN-1 safe to approve?" in Rovo and get the same checks, with cell evidence.

## Support

Open an issue in this repository: <https://github.com/tnstjddlrl/sheet-signoff/issues>

Please do not attach real company spreadsheets to a public issue. Describe the formula pattern instead, or make a small copy with made-up numbers.

## Documents

- [Agent skill for the MCP tools](skill.md): when an AI agent should call each Sheet Sign-off tool, and how to answer with cell evidence
- [Privacy policy](PRIVACY.md)
- [Terms of use](TERMS.md)
