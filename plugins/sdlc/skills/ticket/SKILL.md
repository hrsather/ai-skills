---
name: ticket
description: Turn a chat about a change into a Linear issue good enough for forge to build on its own, then hand it to forge. Run this when the user says "ticket this", "make an issue for forge", "file this for forge", or wants work done later by an agent instead of now. Like grill-me, but the output is a Linear issue, not a SPEC file.
metadata:
  author: hsather
  version: "1.0"
---

forge treats the issue as the approved spec: once it is delegated, an agent builds, tests and auto-merges it without asking unless something important is ambiguous. So the issue must be as clear as a `grill-me` spec. This is the user's main time investment for the task.

## Steps

1. **Read first.** Find the repo the work belongs in and read the code and docs it touches, so you only ask what the code can't answer. If the work has no repo (checking logs, an account, a question), it is an ops issue.
2. **Grill.** Ask one question at a time (AskUserQuestion in Claude Code, a plain chat question elsewhere), each with a recommended answer first, until these are settled:
   - **Goal:** what problem this solves and for whom.
   - **Done when:** concrete, checkable acceptance criteria. For ops issues: what the findings must answer.
   - **Scope:** what is in, and what is explicitly out.
   - **Constraints:** compatibility, cost, security, anything the agent must not touch.
   - **Verification:** the commands or checks that prove it works.
   - **Decide alone:** what the agent may choose itself. Default: anything reversible within scope.
   - **Capabilities:** external access the job needs (forge `cap:` profiles, e.g. `cap:aws-read`). Default: none.

   Push back on vague answers. Remember forge **auto-merges when green**, so anything risky belongs in Constraints or out of scope. Stop once answers stop changing the plan. For small, already-clear tasks, ask only what's missing.
3. **Draft the issue** in the chat:
   - **Title:** imperative, under 70 characters.
   - **Description:** the seven items above as `##` sections with terse bullets, plus a `## Context` section with the files, links and facts you found in step 1, so the agent doesn't redo the research.
   - **Labels:** `repo:<name>` (the GitHub repo name under the user's account; omit for ops issues) and any `cap:<profile>` labels.
4. **Confirm.** Show the draft and ask for a yes. Edit until the user agrees.
5. **File and delegate** with the Linear tools (the Linear MCP or connector), acting as the user:
   - Create the issue in the team the user names (ask once if there are several and none is obvious), with the labels. Create a missing `repo:` label in that team if needed.
   - Assign or delegate it to the **forge** app user. Assigning an issue to an app delegates it. Delegation must come from the user's own account: forge ignores issues delegated by anyone else.
   - Reply with the issue link and one line: forge starts within a minute in Rex session `forge-<ID>`.

If no Linear tools are available, print the final title, description and labels so the user can paste them, and say that forge starts when they delegate it to forge.
