# Workflow

A ChatGPT plugin for planning a project, approving a plan, checking the work and continuing in a new chat. Includes English and Thai guides and supports Codex workspaces.

## Compatibility and maintenance

We recommend using Workflow in ChatGPT conversations. In two VS Code sessions with Codex, starting a project took 52 and 55 seconds. Access to the same workspace failed once and succeeded on a later attempt. These observations are specific to those tests. The cause is unconfirmed. Response times and workspace access may vary.

Development ends with version 1.0.0. No further releases are planned. You are welcome to fork the project and continue development under the [MIT License](LICENSE).

## Install 1.0.0

1. Download **workflow-1.0.0.zip** from [Releases](https://github.com/gptflow/workflow/releases). Choose the release asset. GitHub’s automatic source archive adds an enclosing directory.
2. In ChatGPT on the web, open Plugins and choose **Add ZIP file** where available. Upload the intact ZIP and enable Workflow.
3. In a new conversation type `@workflow`, select Workflow, then send `start My project`.

## First project

Describe the goal and constraints. Ask for `plan` and review it with `plan status`. When the plan is complete, send `plan ok` on its own to start implementation. Checks run automatically. Use `verify full` to inspect evidence and gaps.

| Command | Purpose |
| --- | --- |
| `help` | Browse commands and examples |
| `status` | See the phase, results and open work |
| `mem add Use Thai for discussion` | Stage a project preference |
| `road add Mobile sync` | Keep a future idea outside the plan |
| `handoff zip` | Export the project for another conversation |

To continue, attach your project ZIP and send `start` with Workflow selected. A fresh conversation needs its own approval. Save pending notes through implementation or a project ZIP before switching chats.

## Scope

This package ships instructions and guides. It installs no local hooks. Approval is conversational. Check important results yourself. In Codex, start uses the current workspace. Local setup and hook sections in the guides refer to a separate development edition excluded from this release.

[English guide](skills/wa-start/references/en.md) · [คู่มือภาษาไทย](skills/wa-start/references/th.md) · [Report an issue](https://github.com/gptflow/workflow/issues)

## License

[MIT](LICENSE)
