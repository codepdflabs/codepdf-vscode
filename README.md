# CodePDF Pack for VS Code & GitHub Copilot

Drop-in configuration wiring **VS Code / GitHub Copilot Agent Mode** to CodePDF's remote Streamable HTTP MCP server (`https://codepdf.dev/api/mcp`).

## Structure

```text
plugins/vscode-copilot/
├── .vscode/
│   └── mcp.json                    # VS Code HTTP MCP server config
├── .github/
│   └── copilot-instructions.md     # Copilot Agent Mode workflow instructions
└── skills/
    └── codepdf/
        └── SKILL.md                # Bundled skill
```

## Install

Copy `.vscode/mcp.json` and `.github/copilot-instructions.md` into your workspace root (or merge the `servers.codepdf` block into your existing `.vscode/mcp.json`).
