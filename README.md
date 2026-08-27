# VibeUI — Claude Code plugin

Pull [VibeUI](https://www.vibeui.studio) templates — production-grade landing pages and UI as single-file HTML plus a matching AI prompt — straight into your project from Claude Code.

## Install

```bash
claude plugin marketplace add Penny777btc/vibeui-plugin
claude plugin install vibeui@vibeui
```

Or inside a Claude Code session: `/plugin marketplace add Penny777btc/vibeui-plugin` then `/plugin install vibeui@vibeui`.

## Use

```
/vibeui:vibeui dark saas landing page
/vibeui:vibeui brutalist portfolio
/vibeui:vibeui            # browse everything
```

(Plugin commands are namespaced by Claude Code; typing `/vibeui` autocompletes to it.)

The command searches the library, previews results, and pulls the chosen template's full HTML + prompt into your project — either as a standalone `.html` file or rebuilt in your stack.

Free templates need no account or setup. Premium templates require a [VibeUI plan](https://www.vibeui.studio/pricing) and an API token from [your profile](https://www.vibeui.studio/profile), exported as `VIBEUI_API_TOKEN` — details in [plugins/vibeui/README.md](plugins/vibeui/README.md).

## Other MCP clients (Cursor, Windsurf, ...)

The plugin is a thin wrapper around VibeUI's public MCP server. Any MCP client can connect directly:

```
URL:       https://www.vibeui.studio/api/mcp   (streamable HTTP)
Header:    Authorization: Bearer vibeui_...    (optional — only for premium access)
```

For Claude Code without the plugin:

```bash
claude mcp add --transport http vibeui https://www.vibeui.studio/api/mcp
```
