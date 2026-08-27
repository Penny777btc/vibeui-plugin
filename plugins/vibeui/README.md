# VibeUI plugin for Claude Code

Pull [VibeUI](https://www.vibeui.studio) templates — production-grade landing pages and UI as single-file HTML plus a matching AI prompt — straight into your project from Claude Code.

## Install

```bash
# add the marketplace (once)
claude plugin marketplace add Penny777btc/vibeui-plugin

# install the plugin
claude plugin install vibeui@vibeui
```

Or interactively: `/plugin marketplace add Penny777btc/vibeui-plugin` then `/plugin install vibeui@vibeui`.

## Use

```
/vibeui:vibeui dark saas landing page
/vibeui:vibeui brutalist portfolio
/vibeui:vibeui            # browse everything
```

(Plugin commands are namespaced by Claude Code; typing `/vibeui` autocompletes to it.)

The command searches the library, previews results, and pulls the chosen template's full HTML + prompt into your project — either as a standalone `.html` file or rebuilt in your stack.

## Premium templates

Free templates work with no setup. Premium templates require a VibeUI Pro or Lifetime plan:

1. Get a plan at https://www.vibeui.studio/pricing
2. Create an API token at https://www.vibeui.studio/profile (shown once — copy it)
3. Export it before starting Claude Code:

```bash
# ~/.zshrc / ~/.bashrc
export VIBEUI_API_TOKEN="vibeui_..."
```

Without the variable set you are treated as an anonymous caller and still get every free template.

## What's inside

- `commands/vibeui.md` — the `/vibeui` slash command
- `.mcp.json` — connects to the VibeUI MCP server at `https://www.vibeui.studio/api/mcp` (streamable HTTP), passing `VIBEUI_API_TOKEN` as a Bearer token when present
