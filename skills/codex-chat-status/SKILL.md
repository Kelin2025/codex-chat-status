---
name: codex-chat-status
description: Track outstanding tasks with emoji and counts in the current Codex Desktop chat title. Use when asked to maintain chat title status or when standing instructions request it. Applies only to the current desktop chat.
---

# Chat status

Use the current-chat title tool at the start of work, whenever status changes, and before pausing or finishing. Preserve the descriptive title and replace the entire previous status prefix, including counts. If the title is empty, choose a short topic without sensitive details. If renaming fails or the tool is unavailable, continue working and disclose the limitation.

## Reconcile the whole conversation

Review earlier requests, handoffs, findings and the answer you are about to send, especially after resuming. Track each independent deliverable once. Group retries, implementation steps, alternatives for one fix and related questions with their parent task. Keep unresolved items across turns until completed, declined, cancelled or superseded.

Assign each open item the first applicable row, in order.

| Mark | When to use it |
| --- | --- |
| 🔴 | Authorized work requires a decision, access, approval or manual action from the user to proceed. |
| 🟠 | The work is otherwise complete and its changes are still staged, unstaged or untracked. |
| ⚪ | An external dependency or failure prevents progress and the user has no action to take. |
| 🟡 | Work or active monitoring is underway. |
| 🟣 | A diagnosis, review or plan identified a concrete improvement the user has yet to accept or decline. |

A suggestion grants no authority to act. If the user accepts some proposals, move those into active work and retain the rest. Keep already authorized fixes under their actual work status.

For one open item, use just its mark before the title. For several, show each nonempty group as `mark[count]` in table order, separated by spaces. Omit closed items. When leaving several items open, briefly list each with its status and next step in the reply. Identify the checkout and files for any outstanding edits, including blocked work.

## Close only after review

Use 🔵 only for a purely informational exchange with no open work or concrete proposals. A question can lead to actionable findings.

Use 🟢 once all work is resolved and required verification is complete. Inspect Git status in every affected checkout and confirm task edits are committed. Ignore unrelated changes. Confirm outputs outside Git are saved and report their locations. Keep requested pushes and deployments open until verified. Never commit, push or deploy just to change the indicator.

## Example

A recipe book review suggests adding an index, correcting oven temperatures and labeling allergens. Use `🟣[3] Recipe book`. If the user asks for the index only and defers the rest, use `🟡[1] 🟣[2] Recipe book` during editing. Once the index is ready but uncommitted, use `🟠[1] 🟣[2] Recipe book`. After an authorized commit, keep `🟣[2] Recipe book` even if the next turn is a simple question.
