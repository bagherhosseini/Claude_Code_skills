# Claude Code Skills & Plugins

This repository contains a collection of skills, plugins, and tools designed to extend the capabilities of **Claude Code**. These resources help automate workflows, enforce best practices, and provide specialized domain knowledge to your AI assistant.

## 📂 What's Inside?

The [`skills/`](./skills/) directory contains a wide range of plugins that enhance Claude's abilities:

- **Development Workflows**: Tools for feature development (`feature-dev`), PR reviews (`code-review`), and git automation (`commit-commands`).
- **Specialized Knowledge**: Expert guidance for specific domains like animation (`animation`), ethical design (`design`), and MCP server building (`mcp-builder`).
- **Safety & Quality**: Hooks for security checks (`security-guidance`) and code verification.
- **Agent Extensions**: Custom agents and tools to handle complex tasks autonomously.

For a complete list of available plugins and their details, check out the **[Skills Directory README](./skills/README.md)**.

## 🚀 Getting Started

To use these plugins with Claude Code:

1.  **Explore**: Browse the [skills directory](./skills/) to find plugins relevant to your needs.
2.  **Install**: Follow the specific instructions in each plugin's folder. Many can be used by simply pointing Claude to the directory or copying the relevant files.
3.  **Create Your Own**: Use the [`skill-creator`](./skills/skill-creator/) or [`plugin-dev`](./skills/plugin-dev/) plugins to build custom tools and workflows for your team.

## 📚 Documentation

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/overview)
- [Plugin System Documentation](https://docs.claude.com/en/docs/claude-code/plugins)
- [Agent SDK Documentation](https://docs.claude.com/en/api/agent-sdk/overview)

## 🤝 Contributing

Contributions are welcome! If you have a useful skill or workflow:

1.  Follow the structure outlined in the [`skill-creator`](./skills/skill-creator/) guide.
2.  Ensure your plugin includes a valid `README.md` and metadata.
3.  Submit a Pull Request.

---

_Extend your AI's capabilities with specialized skills._
