# Sheet Sign-off privacy policy

Last updated: 9 December 2026

Sheet Sign-off ("the app") is a Forge app for Jira Cloud. This page says what data the app reads, what it stores, and where.

## Where the app runs

The app runs only on Atlassian Forge, Atlassian's hosting platform for apps. It has no servers of its own. It sends no data outside Atlassian: the app declares no external network access (egress).

## What the app reads

The app uses the Jira permissions `read:jira-work` and `write:jira-work`. It reads:

- `.xlsx` files attached to Jira work items, plus their file name, size and upload time
- the key, summary and project of those work items

It reads them only when one of these happens:

- someone opens the Sheet check panel or the Sheet health page
- someone asks the app's Rovo agent or tools a question
- a workflow transition runs that has the app's validator on it

## What the app stores

The app stores data in Forge storage (the `storage:app` permission). Forge storage is hosted by Atlassian and kept separately for each Jira site. It holds:

- **Check results for each spreadsheet**: attachment id, work item key, file name, size, risk score, and the findings. Each finding has the sheet name, the cell address, the problem, the formula and suggested fix, and the cell values needed to explain the problem (for example, a number typed over a formula, or a total before and after the fix).
- **Comparison results** between two versions of a spreadsheet.
- **Links** between a checked spreadsheet and the fix task created for it.
- **Sample data state**: whether the demo sample was loaded into a project.

The app does not store Atlassian account IDs, names or email addresses. It does not use analytics or tracking.

## Logs

The app writes short messages to the Forge app log when a background check finishes and when something goes wrong, for example when a file cannot be read. A message can include a work item key, an attachment id or a file name. The developer uses these logs only to fix problems. After installing the app, a site admin can turn off the developer's log access, or view and download the logs, at admin.atlassian.com.

## What the app creates in Jira

The app creates Jira content only when a user clicks a button for it:

- **Load sample data** creates sample work items and attaches sample spreadsheets.
- **Attach the fixed budget (v3)** attaches a sample file.
- **Create fix task** creates a sub-task.

## How long data is kept

Check results stay in Forge storage while the app is installed. When the app's checking engine changes, files are checked again and new results are stored. When a site uninstalls the app, Atlassian deletes the app's Forge storage for that site under its Forge data retention rules. Work items and attachments the app created are ordinary Jira content. You can delete them in Jira.

## Questions

Open an issue at <https://github.com/tnstjddlrl/sheet-signoff/issues>. Do not attach real company spreadsheets to a public issue.
