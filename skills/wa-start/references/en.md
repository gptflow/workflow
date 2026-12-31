# Getting Started Guide · Workflow 1.0.0

Workflow helps you agree on a goal, build a solution and check the result with AI.

```mermaid
flowchart LR
    A([Start]) -->|Automatic| B["Idea<br/>(Optional)"]
    B --> C[Plan]
    C -->|plan ok| D[Implement]
    D --> E[Verify]
    E --> F([Completed])
    style A fill:#2878C8,color:#FFFFFF,stroke:#2878C8
    style B fill:#EFF6FF,color:#1E5A96,stroke:#60A5FA,stroke-dasharray: 5 5
    style C fill:#E3F0FF,color:#174A7E,stroke:#60A5FA
    style D fill:#E3F0FF,color:#174A7E,stroke:#60A5FA
    style E fill:#E3F0FF,color:#174A7E,stroke:#60A5FA
    style F fill:#2878C8,color:#FFFFFF,stroke:#2878C8
```

Idea is the optional Brainstorm step. Use `plan` or `plan ai` to carry forward agreed decisions. The same steps work for writing and other projects. Use available external tools at any stage within existing permissions and scope.

`manual` lists nine chapters. Try `manual 3` for chapter three, `manual th` or `manual en` for language and `manual file` for the original guide.

Verify checks changed, affected and unevidenced behavior. Fresh PASS, prior REUSED and SKIPPED with reasons are separate.

Step | Description
--- | ---
Start | Describe your goal. If you are comparing options, use idea to explore tradeoffs. When the goal is clear, go straight to plan.
Plan | Use `plan` to work together or `plan ai` for a proposal. Read the full revision with `plan status` and check the scope, files, tests and pending decisions.
Implement | **`plan ok` starts work on a complete visible plan.** Keep the delivered files in Chat. Local work updates the project folder directly.
Verify | Compare actual and expected results. Continue testing, request a change with `implement`, or use `verify to plan`.
Exit | Review open questions and unsaved work. You can stop early. Use handoff zip before leaving if you want to carry pending decisions into another chat.

> **Idea helps you decide what to do and why. Plan defines how to do it and how to verify success.**

> **Tip:** You can return to any previous step by typing its command, such as `plan` or `idea`.

# Installation & activation

Standalone Skills (Codex) · `python setup.py skills` installs three skills and both manuals without hooks. Use the original package for `python setup.py remove-skills`. Extra or edited files stop removal. Do not install alongside the plugin.

Extract the outer ZIP once. Choose one edition under editions/. Keep the outer archive for development and recovery.

## Chat

In a supported plugin upload screen select workflow-1.0.0.zip intact. Enable or connect Workflow, select it in a new chat and type start. Expect seven menu choices. No Python or local hooks are needed.

Type `@workflow` in ChatGPT and select Workflow. Both editions display Workflow. The standalone local installer below is separate and is not included in the public plugin.

Try `@workflow start` in ChatGPT. Test `$workflow start` only if resolved by the CLI or VS Code picker. Otherwise select `$wa-start start`. Check each client and hooks separately.

## Windows & POSIX

Extract workflow-codex.zip to a stable folder. Use Python 3.10+ and a compatible Codex CLI. Open a terminal there. Run each command separately.

`Windows     .\workflow.cmd install     →     .\workflow.cmd verify`

`POSIX          python3 setup.py install     →     python3 setup.py verify`

Review SessionStart and PreToolUse in /hooks. Trust only reviewed code. Replace verify with demo to create Workflow-Demo in your home folder. Restart Codex there, type $wa-start start, then status. Check the project name and confirm a harmless shell request is blocked before granting it.

For your own project follow workflow/README.md inside the Local edition. Chat installation does not activate Local hooks.

# Your first project

On successful start the project name leads. The italic footer identifies the plugin version only on start. An empty folder begins in Idea with no project version or revision.
Installed rules define capabilities. Other chats cannot approve work or supply project state. Reports distinguish source code, automated tests, observed live behavior and user verification. Conflicts stay visible until investigated.
Mem and road previews share ID, text, source, reason, save status and before/after counts. Road also shows target and work status separately.

## 1   Start a Python discount calculator

`start Discount`

New work starts in Idea. See chapter 4 for saved work.

“Write a Python function for whole-baht purchases. Give 5% off at 1,000 baht or more. Reject negative amounts. No graphical interface.”

Expect a summary. Specify that the function returns the discount to two decimal places. When the scope is clear, ask for a plan.

## 2   Review the plan

`plan ai`

`plan status` — Look for a revision, discount.py and tests. For 999 expect 0.00, for 1,000 expect 50.00 and for 1,200 expect 60.00. Ask for changes before approving development.

## 3   Build     /     4   Verify

`plan ok`

Development and checks run together. Review the delivered files. For details use the optional command below.

`verify full`

Compare the discount to the expected amount and confirm that −1 is rejected. Keep any failed example.

While in Verify, send a screenshot or ask for more checks without repeating `verify`. Discussing a change leaves the files untouched.

## 5   Exit

Use status, review the proposed saves, then type exit. Expect INACTIVE and a reminder of unsaved work.

## A shorter route

Skip Idea with `plan` or `plan ai`. Review the complete proposal before typing `plan ok`. Typing `ok` or `implement` in Plan leaves it unapproved.

# What's Next?

## Main flow

![Start → Idea (optional) → Plan → plan ok → Implement → Verify → Completed](flow-en.png)

### Continuity and acceptance

Opening a handoff summarizes results and open work. Use `status full` for details.
Automatic and manual verification apply the same standard. Review uncovered cases and intermediate states before delivery. Reuse valid results and explain any targeted retest. Report new findings. After implementation you are already in Verify. Send your findings directly.
When you accept delivery, all four choices appear together: `idea`, `plan`, `handoff zip`, `exit`. Untested items stay NOT RUN. Workflow will not request a ChatGPT Memory update from acceptance. Project mem operates independently. Personal memory never grants approval or establishes acceptance. Host memory behavior is controlled separately.

For missing details choose a recommendation, another option, your own answer or delegate. Review labeled assumptions before plan ok. Workflow checks every commitment including media and layout. Missing photographs cannot pass as graphics. If blocked, review the gap and options.
Chat sends 1–2 files directly and bundles 3+ in one ZIP. Count required AGENTS.md, MEMORY.md and HANDOFF.md after filtering caches. No empty controls. Identical saved files in the same project are reused when confirmed. Explicit handoff zip and verify zip always export archives.
After user acceptance review open items and Pending Mem. Choose idea to explore another release, plan for defined work, handoff zip for later or exit to finish. Verify, version and revision stay unchanged until you act.
Use status across days with intact context. For a new session use start with a validated handoff. Idea, Plan and Verify reopen in place. Unfinished Implement returns to Plan for fresh approval. No grants transfer. Review project, version, revision, phase, progress, AI and user results, and unfinished work. Request handoff zip before switching if direct files lack context.

New projects and projects without history enter Idea. A menu or reopening the active project preserves your phase. You can type plan immediately. Move forward in order. Use plan ok to approve the reviewed plan and begin implementation.

After implementation, AI checks the result, briefly reports problems and repairs in-scope defects while making progress. No repeated command is needed. If progress stops, review the obstacle and return to plan or idea. Once automated checks pass, review the delivery and request test instructions if needed. Use exit when satisfied, handoff to continue elsewhere, or return to an earlier phase. Manual verify gives a short report. Use verify full for details without rerunning unchanged checks.

For everyday use, type the phase name to go back. Agreements and confirmed open bugs follow you across phases. From Verify, idea continues the discussion, plan drafts the agreed work and implement continues it directly. Use verify to plan when you want to select individual findings. Deferred, rejected, removed, unconfirmed and verified fixed items stay out. Notes remain independent.

## Fix a defect or add a feature?

If a 1,000 baht purchase earns zero instead of 50, use `implement fix the 1,000 baht boundary` or `implement D01` for a named defect. Use `implement` alone for the clear outstanding repair. A small change such as a filename suffix can go directly to implementation. Recheck import and export compatibility.

After delivery, try `implement add a Cancel button`. This starts the next revision. Checks follow automatically.

`plan beta.2 Add coupon support`

This pauses Beta.1 and requests planning. Check the target before plan ok. Only one version is active.

`status beta.1`

Inspect earlier progress without switching. Use status full to see all versions.

`start`

Attach the matching project ZIP. Earlier approvals are historical only.

## Changing direction

Say “Use 0.1.0 for the next release.” The target changes in the plan first. Source changes wait for approval.

A question keeps the current phase. Outside Plan, if a new idea changes scope, choose A to explore ideas or B to continue with the existing scope. Explicit phase commands go straight to the requested step.

# Everyday decisions

## A result needs a decision

Suppose the shop later accepts 999.995 baht. Rounding before the threshold gives a 50 baht discount. Comparing first gives zero. Ask the shop which rule applies. Keep NEEDS DECISION visible until resolved.

## Changing your mind

“Change the threshold to 1,500.” Review the revised plan. If a new idea is open for discussion, choose A to revise, B to explore ideas or C to keep scope. A here only revises the plan.

## Move from Chat to Local

`handoff zip`

Extract the ZIP to a clean local folder. Review local rules and open the folder with `start` in Codex. Confirm identity and revision.

## Switch projects or chats

## Protecting Your Work

> **Before your chat fills up** save important decisions yourself. During Idea or Plan the only copy may be in the conversation. If a build is interrupted, only earlier deliveries may be available. Keep the latest download for each project.

- `handoff` gives a short prompt and a link to the latest available ZIP. Copy it yourself.
- `handoff file` exports the full Markdown summary, including the current plan when available. Bring the matching source separately.
- `handoff zip` includes the project and a fresh HANDOFF.md. Every project ZIP, including a Chat build, has this file. Local builds edit the folder directly.
- After a chat-only verification use `verify zip` to keep the report. Open a new chat with the latest project ZIP and type `start` with the attachment. Review the remaining work before continuing.

## Keep the test results

`verify zip`

`verify` reports in chat. `verify zip` adds tests/verification-report.md, HANDOFF.md and authorized notes. Reuse results when source, inputs, tests, criteria and environment match. Only missing or affected checks run. Failed or unavailable checks stay visible. The version stays unchanged.

Repeated decisions are skipped. Resolve conflicting entries before export. If delivery fails, keep the conversation open and retry only after checking what was saved.

# Command reference

## Syntax

`<command> [version] [description]`

Brackets mark optional parts. Omit the brackets. Example: plan beta.2 Add coupons. Use a full version if the alias is ambiguous.

## Eight main commands

start   •   ChatGPT asks for a name. Codex CLI and VS Code use the current workspace. Active work keeps its phase.

idea   •   Clarify one decision at a time. Skip when the goal is clear.

plan   •   Plan together. Use plan ai for an immediate proposal.

implement   •   Work on the current task. Use plan ok to move forward from Plan.

verify   •   Brief report. Use verify full for details or verify zip for a report archive.

status   •   Short progress report. Use status full for evidence and history.

handoff   •   Chat summary. Add file for Markdown or zip for the project.

exit   •   Stop the workflow. Local hooks stay enabled.

## Starting a project

**ChatGPT** — Type `start <name>` for a new project with the supplied name. No ZIP or AGENTS.md is needed. Attach an existing project ZIP with `start` to continue. Bare `start` asks for a name after the menu if no project is active. Ask for naming help to see three names. Choose 4 for another set, 5 to name it yourself, or type the name directly. The original goal carries into Idea.

Ask only “What would you like to name your project?” without examples. With active work show the menu without asking again. Ask for manual checks when needed.

**Codex CLI and VS Code** — Type `start` to open a workspace. Workflow uses the saved project name or the folder name. If multiple folders are possible, select the intended one. `project <name>` changes the name used by `handoff zip` while keeping the same directory and project ID. The same rules apply to local and remote skills. An attached project ZIP takes priority.

Use `project` to see the name or `project <name>` to change it for future deliveries. ID, notes, phase, plan, approvals, history and revision stay intact. Source files keep their names.

## Approval and shortcuts

`plan status` shows the latest full plan, approval, progress and pending mem without changing anything. If absent, use `plan` or `plan ai`.

Agreements in the conversation can form a plan. Once the full plan is visible, type `plan ok` or `PLAN OK` to start. If details are missing, review the completed proposal and approve again. Only the current plan can be approved. Tool permissions remain separate.

Use `plan remove` to choose scope, or `plan remove 3`, `plan remove 1,3,5` or `plan remove B11-003`. Review IDs and counts. Cancel keeps everything. Confirming advances one revision, preserves history, notes, outputs and surviving IDs, and revokes approval. Removing every item leaves no active plan. Use plan clear for tracking only.

### Choose what to keep

Use `mem add` to list agreed decisions for later or `plan add` to put them directly into a proposal. Choose `1`, `1,3`, `all` or `cancel`. Invalid numbers change nothing. Duplicates already in the destination are skipped. With no new items your phase stays unchanged.

For a writing project, `mem add Readers prefer short paragraphs` previews a pending note. `plan add Include three interview questions` creates or updates the plan for review. Neither starts writing.

### Revision and ZIP names

First plan R001. A material edit makes R002. Approval, internal repairs and rechecks keep R002 through delivery. A requested change after delivery advances once to R003. Never count the same change twice.

Examples: `guide-1.0-R003.zip`, `guide-1.0-R003-verified.zip`, `guide-1.0-R003-handoff.zip`. Without a version, use `guide-R003.zip`. An incomplete report uses `-verification-report`. Keep different snapshots separately. Exit can end a session before completion.

Ordinary ZIP delivery uses the base name and includes HANDOFF.md. Only `handoff zip` adds `-handoff`. Only `verify zip` adds `-verified` on complete success or `-verification-report` otherwise.
Workflow checks a staged copy and the final archive, excluding unnecessary caches, test leftovers and secrets while preserving originals and required assets. Each approved criterion gets its own expected result, observation, evidence and status. Additional checks count separately. A page layout check or data round trip can reveal a failure even when other tests pass.

`help` · `help full` · `help plan ai` · `help plan status`

## Mem

`mem` lists IDs, summaries, sources and dates. Use `mem topic 3` for original headings and subheadings or `mem 3`, `mem 1,3`, `mem all` for full notes. Search with `mem find ส่วนลด` or `mem find Windows`. Full notes show creation and edit times when known. Reading leaves timestamps unchanged. You decide which notes to retain.

### Clearing project notes

Type `mem clear` to see counts and choose A Pending, B Saved, C All or D Cancel. Check affected entries and confirm separately. Cancel leaves everything unchanged. Empty selections need no confirmation.

- `mem clear pending` immediately cancels queued changes after confirmation.
- `mem clear saved` queues removal at the next authorized save. Pending additions survive. Resolve conflicting edits or removals first.
- `mem clear all` cancels pending changes on confirmation and queues removal of saved entries.

Example with two saved notes and one pending addition: clearing Saved leaves the new note to be saved. Clearing All leaves no notes after saving. With no notes, the project ZIP omits MEMORY.md. The next nonempty save recreates the file. Clearing leaves your plan, phase, approval and history intact.

**Roadmap and Memory**

Use road for future work and mem for decisions. Try “Keep device sync on the mobile and web roadmap” or `road add Mobile and Web sync`. Targets are optional and may be shared. New items are Open. Review proposed changes to In Progress or Completed. Edit or remove entries yourself. Suggestions need your agreement. Staging never expands active work.
Use the same operations below with road instead of mem. Try `road find Mobile`, `road status`, `road edit RM001`, `road clear pending`, `road to plan` for selection or `plan to road all` for a pending copy. Transfers grant no implementation approval.
Codex Local only — `mem save` or `road save` writes just the corresponding reviewed queue to MEMORY.md or ROADMAP.md in the project without ZIP. Chat keeps Pending until authorized implementation, handoff zip or verify zip. These checkpoints handle both stores. Check failed saves before closing. Local implementation edits in place.
Status summarizes outstanding work. Diagnose failures first. Verification chooses tools automatically and reports browser gaps separately from simulated results.

`mem add Use whole baht`

`mem edit Change whole baht to two decimals`

`mem remove Whole baht constraint`

Use `mem` to see Saved and Pending. Changes wait for implementation, `handoff zip` or `verify zip`. Equivalent entries are skipped. Removing a pending addition cancels it. Notes never change your scope, phase or approval by themselves.

### Choosing notes for a plan

On opening, load Memory and Roadmap automatically, show Saved/Pending counts only and continue. Use mem or road to review, and mem to plan or road to plan to select development items explicitly.

- `plan to mem` lists remaining work. Pick IDs by displayed number, e.g. `1,3`, `all` for the displayed list or `cancel`. Unknown and unverified work remains open. With no remaining work you get a message.
- `plan to mem all` copies the full active plan. Both commands stage Pending notes without approvals. Check `mem status`, review the preview and use `handoff zip` to save.
- `plan clear` reports when no plan exists. With all items complete, confirm or cancel. With open work choose A to stage remaining work and clear after successful save, B to clear completed items, C to clear all without copying, or D to cancel.
- `plan clear completed` and `plan clear all` show affected IDs and counts before confirmation. Neither changes existing notes or phase. Full clear removes active approval. History stays available. On save failure A retains the plan and Pending notes for retry.
- Idea starts with the problem and desired result. Answer only missing questions. Verification records evidence for PASS or FAIL, a specific obstacle for BLOCKED and untested cases as NOT RUN. Reuse requires matching evidence.
- `mem to plan` drafts from selected notes. For example, select a future Windows feature only when ready to plan it.
- `verify to plan` enters Plan immediately, then lists findings. Empty results and cancellation leave you in Plan.

Select `1`, `1,3,5` or `all`. Use `cancel` to skip import. For a revised plan, review it before `plan ok`.

> Keep notes concise. About 100 entries is a guideline, not a limit. Consider an LLM Wiki for a large knowledge collection.

Older projects can still read PROJECT_MEMORY.md. Review migration before saving under the new name. Keep the original and resolve conflicting copies before merging.

# Troubleshooting

## No menu or Connect unavailable

Check that you selected Workflow and the Chat edition ZIP. If the interface lacks plugin upload, check availability with the workspace owner. A project ZIP is for start.

## Duplicate ZIP or conflicting handoff

A numbered filename does not establish freshness. Compare project ID, revision, timestamp and completed work. If records disagree, choose the authoritative snapshot before edits.

## Local tool denied

Check the working folder and project records. Each required record must be nonempty UTF-8 and at most 32,768 bytes. Read the complete file if the session shows INCOMPLETE.

Only simple structured reads of selected documents can skip approval. Shell commands still require review. Inspect every argument. If acceptable, personally run the displayed permission command in a separate terminal at the project root. Retry the identical action once within five minutes.

Never approve a command that changes the guard or creates its own permission. Keep the system sandbox active. Hooks cannot enforce actions they do not receive.

## Changed rules

In marked Local folders, trusted hooks check AGENTS.md even after exit. Restart after changes. Never substitute another project's files.

# Update & uninstall

## Before switching versions

Keep the working installer and a separate project backup. Save pending decisions. Record the installed version and source directory. Keep project files outside the installer folder.

## Chat

The 0.0.4 pilot used Advanced → Upload new version on the existing plugin. If available, select the new inner Chat ZIP there. Adding the same name again failed in that pilot. To stop using it, disconnect or remove it through the available plugin controls.

## Local


For the same registered path, close Codex and back up the old installer. Extract the new local package cleanly at that path. Run `.\workflow.cmd update` or `python3 setup.py update`. The alias `refresh` does the same. Disabled installations remain disabled. Check version and cache contents with verify, restart and review hooks. Uninstall is separate.
Use the registered installer folder. Confirm the wa-local marketplace belongs to this installation before removal. Choose the command for your system only.

`Windows     .\workflow.cmd uninstall`

`POSIX          python3 setup.py uninstall`

For an earlier POSIX package without setup.py, use the CLI plugin manager to remove workflow@wa-local and its dedicated marketplace. Install the replacement from a new folder. Repeat chapter 2 and review hooks again. If the version check fails, stop and restore the prior installer.

Installation and upgrade paths await live verification. Never remove your project to uninstall the plugin.

## Guide updates are optional

Edit both Markdown guides and run `python build.py` to package them.

# Frequently asked questions

## Do I need to exit after a failed check?

No. Continue checking, request a fix with `implement`, or enter Plan with `verify to plan`.

## Can I skip brainstorming?

Yes. Try plan with a clear goal. The menu is optional.

## Can I leave before verification?

Yes. Review status and save what you need before exit. Verification stays unfinished. Use start for the menu or attach the latest files.

## Does start restore my code?

No. Keep each version’s ZIP. Resolve conflicting records before making changes.

## What gets saved automatically?

Pending decisions live in chat. Review them before implementation, handoff zip or verify zip. Keep the delivered ZIP. Unchanged mem stays untouched. Stricter project rules may require separate consent.

## How do I request a new feature?

Try plan beta.2 with a short description. See chapter 4 for the coupon example.

## R009 • Verify
Continue from the latest evidence per condition. Reuse unchanged passes and address open failures first. Ask for test steps and expected outcomes when needed. Test Workflow in a separate chat and retain the development chat.
