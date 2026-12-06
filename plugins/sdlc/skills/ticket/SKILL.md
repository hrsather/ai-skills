---
name: ticket
description: Turn a chat about a change into a Linear issue good enough for forge to build on its own, then hand it to forge. Run this when the user says "ticket this", "make an issue for forge", "file this for forge", or wants work done later by an agent instead of now. Like grill-me, but the output is a Linear issue, not a SPEC file.
metadata:
  author: hsather
  version: "1.1"
---

forge treats the issue as the approved spec: once it is delegated, an agent builds, tests and auto-merges it without asking unless something important is ambiguous. So the issue must be as clear as a `grill-me` spec. This is the user's main time investment for the task.

forge runs two kinds of issue. A **code** issue has a `repo:<name>` label: forge works in a fresh worktree of that repo and merges the PR when green. An **ops** issue has no `repo:` label (checking logs, an account, a question): forge investigates and posts its findings on the issue, with no PR.

For repo upkeep without a known fix (missing or stale `AGENTS.md`/`CLAUDE.md`, no CI, missing setup steps, test gaps), file a `flow:improve` issue instead: `repo:<name>` plus `flow:improve`, with a `## Why` that lists the evidence. forge runs a read-only audit of the repo and files each concrete fix as its own issue for the user to promote. Agents inside a forge job don't use this skill: they run `forge request improve <repo> "<why>"` (an audit) or `forge request feature|bug <repo> "<title>" "<body>"` (to triage), which file or reuse the issue for them.

## Steps

1. **Read first.** Find the repo the work belongs in and read the code and docs it touches, so you only ask what the code can't answer. forge only builds repos under the user's own GitHub account; if the work belongs elsewhere, say so and stop.
2. **Grill.** Ask one question at a time (AskUserQuestion in Claude Code, a plain chat question elsewhere), each with a recommended answer first, until these are settled:
   - **Goal:** what problem this solves and for whom.
   - **Done when:** concrete, checkable acceptance criteria. For ops issues: what the findings must answer.
   - **Scope:** what is in, and what is explicitly out.
   - **Constraints:** compatibility, cost, security, anything the agent must not touch.
   - **Verification:** how to show it works **before merge**: the tests to add or run, the commands and their expected output, or the evidence to put in the PR. Use as little production code as possible to prove it: tests, scripts, a sandbox or a dry run, not new code paths added only for the check. For ops issues: how to back up each finding. forge's spec judge rejects or fills in an issue without this.
   - **Decide alone:** what the agent may choose itself. Default: anything reversible within scope.
   - **Capabilities:** external access the job needs. Choose only from the `cap:` labels that already exist in Linear; never create one. If the job needs access no existing label gives, say so and stop. Default: none.

   Push back on vague answers. Remember forge **auto-merges when green**, so anything risky belongs in Constraints or out of scope. Stop once answers stop changing the plan. For small, already-clear tasks, ask only what's missing.
3. **Draft the issue** in the chat:
   - **Title:** imperative, under 70 characters.
   - **Description:** the seven items above as `##` sections with terse bullets, plus a `## Context` section with the files, links and facts you found in step 1, so the agent doesn't redo the research.
   - **Labels:** `repo:<name>` (the repo's name, without the owner; omit for ops issues), `flow:improve` for an audit, and any `cap:` labels.
4. **Confirm.** Show the draft and ask for a yes. Edit until the user agrees.
5. **File and queue** with the Linear tools (the Linear MCP or connector), acting as the user, in this order:
   - Make sure the `repo:<name>` label exists in the team the user names (ask once if there are several and none is obvious); create it in that team if missing. Make sure a `forge:auto` label exists too; if missing, create it as a workspace label.
   - forge delegates any issue in Todo labeled `forge:auto` to itself within about 20 seconds once nothing open blocks it, so the blockers must be in place before the issue reaches Todo. Create the issue in **one call**, in Todo, with all its labels plus `forge:auto` and any issues it depends on as "blocked by" relations (`blockedBy`). If the tools can't set relations at creation, create it in Backlog, add the relations, then move it to Todo last.
   - Don't assign it. Only if the user asks to start it now, also set the **forge** app user as the assignee (assigning an issue to an app makes it the delegate; forge still waits for open blockers). It must be done from the user's own account: forge rejects issues anyone else delegates.
   - Reply with the issue link and "queued for forge" ("delegated to forge" if you assigned it), naming any open blockers it will wait on.

If no Linear tools are available, print the final title, description and labels, and tell the user what to do from their own Linear account: create the issue in Backlog with those labels plus `forge:auto` (creating a missing `repo:` or `forge:auto` label first), add any "blocked by" relations, then move it to Todo.
