# Claude-Kimi Bridge

> Use Claude Code with Moonshot's Kimi K2 API - a cost-effective alternative that doesn't interfere with your Claude Max subscription.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20WSL%20%7C%20Windows-blue)]()
[![MCP](https://img.shields.io/badge/MCP-Compatible-purple)]()

## What is this?

**Claude-Kimi Bridge** is a lightweight TUI wrapper that lets you run Claude Code powered by [Moonshot's Kimi K2](https://platform.moonshot.ai/) instead of Anthropic's API. It uses inline environment variables, so your existing Claude Max configuration remains untouched.

### Why use this?

- **Cost-effective**: Kimi K2 is ~10x cheaper than Anthropic's API
- **Non-invasive**: Doesn't modify your `~/.claude/settings.json`
- **Simple**: One command to switch between Claude Max and Kimi K2
- **Secure**: API key stored locally with restricted permissions
- **MCP Compatible**: Works with Claude Desktop, Cursor, VS Code, and other MCP clients

## Kimi K2 Features

| Feature | Details |
|---------|---------|
| Architecture | Mixture of Experts (MoE) |
| Active Parameters | 32 Billion |
| Total Parameters | 1 Trillion |
| Context Window | 128K tokens |
| Specialization | Agentic coding tasks |

### Cost Comparison

| Model | ~300K tokens cost |
|-------|-------------------|
| Claude Sonnet 4 | ~$5.00 |
| Kimi K2 | ~$0.53 |

## MCP Compatibility

This bridge is compatible with the Model Context Protocol (MCP), allowing integration with:

### Frontend/UI Tools
- **Claude Desktop App** - Native MCP support
- **Cursor IDE** - Full MCP integration
- **VS Code** - Via MCP extensions
- **Any ACP-compatible editor**

### MCP Servers You Can Add
- Database servers (SQL queries)
- Browser automation servers
- File system servers
- Custom tool servers

Learn more: [Kimi MCP Documentation](https://moonshotai.github.io/kimi-cli/en/customization/mcp.html)

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed (`npm install -g @anthropic-ai/claude-code`)
- A Moonshot API key from [platform.moonshot.ai](https://platform.moonshot.ai/)

### Linux / WSL (Bash)

```bash
# Clone the repository
git clone https://github.com/Achitokun14/KIMI-to-Claude-script.git
cd KIMI-to-Claude-script

# Make executable and install globally
chmod +x scripts/kimi
sudo ln -sf "$(pwd)/scripts/kimi" /usr/local/bin/kimi
```

### Windows (PowerShell)

**Option 1 - Add to PowerShell profile:**
```powershell
# Clone the repository
git clone https://github.com/Achitokun14/KIMI-to-Claude-script.git

# Add alias to profile
Add-Content $PROFILE "Set-Alias -Name kimi -Value '$PWD\KIMI-to-Claude-script\scripts\kimi.ps1'"
```

**Option 2 - Add scripts folder to PATH:**
```powershell
$scriptsPath = "$PWD\KIMI-to-Claude-script\scripts"
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";$scriptsPath", "User")
```

## Usage

```bash
kimi           # Opens TUI menu
kimi --direct  # Skip menu, launch Claude directly
kimi --reset   # Reset saved API key
kimi --help    # Show help
```

### First Run

On first run, you'll be prompted to enter your Moonshot/Kimi API key. The key is:
- Stored locally in `~/.claude/kimi_config` (Linux/WSL) or `~/.claude/kimi_config.ps1` (Windows)
- Protected with restricted file permissions
- Never sent anywhere except Moonshot's API

### How It Works

| Command | Backend | Config |
|---------|---------|--------|
| `claude` | Claude Max | Your existing `~/.claude/settings.json` |
| `kimi` | Kimi K2 | Inline environment variables (session only) |

The script sets these environment variables **only for the current session**:
- `ANTHROPIC_AUTH_TOKEN` - Your Moonshot API key
- `ANTHROPIC_BASE_URL` - Moonshot's API endpoint
- `API_TIMEOUT_MS` - Extended timeout for complex tasks

## Configuration

### Manual Setup (Alternative)

If you prefer not to use the TUI wrapper, you can configure per-project:

```bash
mkdir -p .claude && echo '{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "YOUR_MOONSHOT_KEY",
    "ANTHROPIC_BASE_URL": "https://api.moonshot.ai/anthropic",
    "API_TIMEOUT_MS": "3000000"
  }
}' > .claude/settings.local.json
```

> **Note:** Add `.claude/settings.local.json` to your `.gitignore` to avoid committing secrets.

### Reset Configuration

```bash
kimi --reset
```

This removes the saved API key. Your Claude Max settings are never affected.

## Security

- API keys are stored with `chmod 600` (Linux) or restricted ACL (Windows)
- Keys are never logged or transmitted except to Moonshot's API
- The script never modifies your main Claude configuration

## Troubleshooting

### "command not found: kimi"
Make sure the script is in your PATH or the symlink was created correctly.

### "API key cannot be empty"
Run `kimi --reset` and try again with a valid API key.

### Changes not taking effect
Close all Claude Code windows and open a new terminal.

### Skip onboarding
Edit `~/.claude.json` and add `"hasCompletedOnboarding": true`.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Moonshot AI](https://platform.moonshot.ai/) for the Kimi K2 API
- [Anthropic](https://anthropic.com) for Claude Code

## Links

- [Moonshot AI Platform](https://platform.moonshot.ai/)
- [Kimi K2 Documentation](https://platform.moonshot.ai/docs)
- [Kimi MCP Guide](https://moonshotai.github.io/kimi-cli/en/customization/mcp.html)
- [Claude Code Setup with Kimi](https://apidog.com/blog/kimi-k2-claude-code/)
