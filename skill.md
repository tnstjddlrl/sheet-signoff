---
name: sheet-signoff
description: Use when someone asks whether a spreadsheet (.xlsx) attached to a Jira work item is safe to approve, what changed between its versions, which approvals in a project are risky, or asks for a fix task. Calls the Sheet Sign-off MCP tools and answers with cell-level evidence.
---

# Sheet Sign-off: check spreadsheets on Jira approvals

Sheet Sign-off is a Forge app for Jira. Its MCP server is `https://mcp.atlassian.com/forge/8b22d202-508c-4f25-ab3a-f5128db30e28`. A Jira org admin must first turn on "Expose tools to MCP-compatible apps" for the app (Atlassian Administration > Apps > Sites > your site > Connected apps > Sheet Sign-off > TOOLS). Calls run as the signed-in user, so normal Jira permissions apply.

The tools read the formulas in `.xlsx` attachments with a deterministic rule engine, not an AI model. Treat their findings as evidence and quote them. Do not invent extra findings.

## Tools

| Tool | Use it when | Inputs |
|---|---|---|
| `check_spreadsheet` | "Is FIN-1 safe to approve?", "check the budget on FIN-1" | `issueKey` (e.g. `FIN-1`); optional `fileName` (or part of it) when the work item has several spreadsheets. The newest is the default. |
| `compare_versions` | "What changed in FIN-1?", "what changed since v1?" | `issueKey`; optional `fileName` (newer file); optional `olderFile`, as a file name, part of one, or a label such as `v1`. The default compares the newest file with the one before it. |
| `list_project_sheet_health` | "Which approvals in FIN are risky?" | `projectKey` (e.g. `FIN`) |
| `create_fix_task` | Only when the user asks for a fix task | `issueKey`; optional `fileName`. Creates a sub-task (or a linked task) listing the critical cells and suggested formulas. It reuses an existing fix task for the same file. |

In a development install, tool names end in `_development` (for example `check_spreadsheet_development`).

## How to answer

1. **Verdict first.** Use the tool's `verdict` / `safeToApprove`. For example: "Not safe to approve: 7 critical problems in q1_marketing_budget_v2.xlsx."
2. **Then the evidence.** For each critical finding, give the cell (`location`, e.g. `Campaigns!H9`), the problem, the current formula or value, and the suggested formula when there is one.
   - Example: "Campaigns!H9: the number 36000 was typed over the formula. Restore `=SUM(E9:G9)`."
3. **Name the file you checked.** When a work item has several versions, say which one you checked and that it is the newest. The approval decision follows the newest file.
4. **For changes**, list the cells that changed (before → after), then the new and fixed problems. If the user named a version ("since v1"), pass it as `olderFile`.
5. **For a project**, the list is grouped by work item: the riskiest first, judged by its newest file. `issuesNotSafeToApprove` counts work items whose newest file has critical problems. Older versions that a newer upload fixed do not count.
6. **Leave the decision to a person.** Say what the check found. If there are no findings, say "no critical problems found", not "the numbers are correct".

## Status values to handle

- `checked` / `compared` / `ok`: normal results. `moreFindings` or `moreChanges` above 0 means the list was shortened. Say how many more there are.
- `checking`: a large file or comparison is running in the background. Say so, and offer to check again in a minute.
- `could_not_check` / `could_not_compare`: pass on the `message` (for example, the file is password protected or not a real `.xlsx`).
- `need_input`: ask for the missing work item or project key.
- `no_spreadsheet`, `no_previous_version`, `older_version_not_found`: say so. `older_version_not_found` includes the list of files on the work item, so the user can pick one.
- `not_found` / `error`: the work item does not exist, or the user cannot see it.
- Old or other formats (`.xls`, `.xlsm`, `.xlsb`, `.csv`, `.ods`, `.numbers`) are not checked. Pass on the reason the tool gives, which tells the user to save a copy as `.xlsx`.

## Limits

- The checks cover common formula mistakes:
  - broken references (`#REF!`)
  - numbers typed over formulas
  - totals that stop short of the table
  - numbers stored as text
  - formulas that differ from their row or column
  - missing `$` in copied references
  - hard-coded numbers inside formulas
- The checks do not judge whether the business assumptions are right.
- Very large workbooks are checked up to a cell limit.
