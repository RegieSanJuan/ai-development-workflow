# AI Development Workflow

An approval-driven workflow for coordinating AI agents across software projects. A central interface tracks the task, a local knowledge base supplies project context, and an isolated Git worktree holds the implementation.

## How a task moves

1. Select a project from a local registry and load its approved context notes.
2. Ask the planning agent to propose the change, scope, and verification steps.
3. Approve the plan before the implementation agent changes files.
4. Implement in a Git worktree and record the checks run against the resulting commit.
5. Have a separate reviewer inspect the diff and evidence against the approved plan.
6. Approve integration, then update the project notes with decisions and follow-up work.

## Connect the components

| Component | Connection |
| --- | --- |
| Orchestrator | Use a dashboard or agent interface to record tasks, approvals, reviewer notes, and test results. Hermes can coordinate the steps. |
| Implementation agent | Sign in to Codex locally using an authorized account. Pass the worktree path, approved plan, and context notes with each task. |
| Knowledge base | Use an Obsidian vault or a Markdown folder. Map each project to an explicit list of context files in a local registry. |
| Git | Give each implementation task a dedicated branch and worktree. Review the diff and verify the commit before integration. |

Copy the [sample registry](project-registry.example.json) to a local file and set the paths for your environment. Resolve context files relative to the vault root and load only the files listed for the selected project. Keep credentials in the tools' local sign-in mechanisms. This repository documents the workflow and its connections. The registry is a sample schema for wiring up your own context loader.

Manual handoffs can run this workflow end to end. Automated delegation, model routing, and usage reporting are optional extensions.
