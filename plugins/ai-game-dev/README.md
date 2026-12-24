# AI Game Developer

Connects your AI agent to your own **Unity**, **Unreal Engine** or **Godot** editor through
[ai-game.dev](https://ai-game.dev), so you can build a game by asking.

## Before you start

1. Install the AI Game Developer plugin in your engine project:
   [Unity](https://ai-game.dev/docs/wiki/unity), [Unreal Engine](https://ai-game.dev/docs/wiki/unreal) or
   [Godot](https://ai-game.dev/docs/wiki/godot).
2. Sign in to your free ai-game.dev account in the editor, and keep the editor open.
3. Install this plugin and sign in to the same account when the agent asks for it.

The agent reaches only editors that are open and signed in to your account. When several are
connected, it asks which one to use.

## What it can do

The exact tools depend on your engine.

- Inspect and change the open scene: objects, nodes, components and properties.
- Create, read, edit and build scripts, and attach them to objects.
- Run code inside the editor. That code has the editor's access to your computer.
- Take screenshots from a camera, the editor viewport or a single object.

Try: "Add a green sphere above the ground and show me a screenshot."

Changes are made in your real project: use version control and review what the agent changed.

## What is inside

- One hosted MCP server, `https://ai-game.dev/mcp`, with OAuth sign-in. No hooks, no
  background processes.
- Three setup guides (skills) for creating a project, installing the engine plugin and signing in.
  They need a terminal on your own computer; a cloud agent uses an editor that is already connected.

## Help

[Documentation](https://ai-game.dev/docs) · [Privacy](https://ai-game.dev/legal/privacy) ·
[Terms](https://ai-game.dev/legal/terms) · support@ai-game.dev
