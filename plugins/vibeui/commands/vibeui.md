---
description: Search VibeUI templates and pull one into this project
argument-hint: [search terms or template id]
---

Help the user pull a VibeUI template into this project using the `vibeui` MCP server (tools: `vibeui_search`, `vibeui_get`).

User input: "$ARGUMENTS"

Follow these steps:

1. **Search.** If the input looks like a template id (a long cuid-like string), skip to step 3. Otherwise call `vibeui_search` with the input as `query` (leave everything empty to browse all). If the user mentioned a visual style ("brutalist", "minimal", "dark", "glassmorphism"...) or an industry ("saas", "portfolio", "ecommerce"...), pass them as `style` / `industry` too.

2. **Present the results** as a short list: name, tags, free vs premium, and the `previewUrl` so the user can eyeball each one in the browser. Ask which template they want unless exactly one is an obvious match for their request.

3. **Fetch it** with `vibeui_get` using the template id.
   - If the response contains `locked: true`, the template is premium and the current token (or lack of one) doesn't cover it. Relay the upgrade message, and tell the user: get a plan at https://www.vibeui.studio/pricing, create an API token at https://www.vibeui.studio/profile, then expose it as the `VIBEUI_API_TOKEN` environment variable (e.g. in `~/.zshrc`) and restart Claude Code. Offer to pick a free template instead.

4. **Deliver the template.** Ask the user (or infer from their request) which form they want:
   - **Standalone page**: save the `html` to a sensibly named `.html` file in the project (e.g. `vibeui-<name>.html`), or where the user asks.
   - **Adapt into the codebase**: use the returned `prompt` and `html` as the design reference and rebuild the template in the project's own stack (React/Vue/etc.), preserving layout, typography, spacing and color exactly.

5. If anything fails with a rate-limit error, wait a minute before retrying.
