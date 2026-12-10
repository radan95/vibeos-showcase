# VibeOS

**One macOS workspace for working with several AI coding agents at once.**

> The source code is private. This page explains why the product exists and how I approached it.

![VibeOS main window with four AI agent panels open side by side and projects in the sidebar](images/workspace.png)

## Why I built it

The idea started with a simple wish: to work on one project with more than one AI model.

Without a shared workspace, that meant jumping between terminal windows, project folders, browser previews and the iOS Simulator. I kept losing track of which agent was doing what, and which one was waiting for me.

The agents were not the bottleneck. Managing them was.

## How I use it

1. I open the project I am working on.
2. I start one terminal or chat with Claude Code and another with Codex.
3. I give each of them a different task on the same project.
4. I follow their work and check the result in the same window.

I use VibeOS every day. It saves me a lot of time, because everything about the project is in one place.

## How I approached it

**Organize around the work, not the tool.** Everything is grouped by project and session. Which AI agent is running comes second.

**Support the agents people already use.** Each has its own strengths, so VibeOS brings them together instead of replacing them.

**Keep the result next to the conversation.** When I work on a mobile app, the iOS Simulator runs inside VibeOS, on the right side of the screen. I can see how the app looks while the agents are still working on it.

![VibeOS with an AI agent panel on the left and a mobile app running in the iOS Simulator on the right](images/simulator.png)

**Make it easy to continue tomorrow.** Work is spread over days. Sessions can be reopened without explaining everything again.

## What it does

- Runs several AI coding agents side by side
- Offers both a terminal and a chat view
- Shows which agents are working and which need attention
- Shares project context between agents
- Includes a built-in browser for previewing websites
- Lets you browse project files and folders
- Runs the iOS Simulator inside the app

## From idea to product

```mermaid
flowchart LR
    A["One project, several AI models"] --> B["First simple version"] --> C["Used on real projects"] --> D["Problems noted"] --> E["Next improvement"]
    E --> C
```

## My part

I defined the problem, the workflow, the interface and the priorities, and tested each version in real work. AI coding agents wrote the code under my direction.

**Built with:** Rust, React and TypeScript

**Status:** working macOS app, in active development, not publicly distributed
