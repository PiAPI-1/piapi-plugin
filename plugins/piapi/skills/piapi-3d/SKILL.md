---
name: piapi-3d
description: "Create downloadable 3D models from images or text with PiAPI."
---

# piapi-3d

Use process_3d. For a single image omit model for the server default, Trellis. For a text-driven Meshy workflow create the untextured preview first, then use preview_task_id for a separately authorized texturing step. Quote each paid stage, respect the total budget, and return actual model links from get_task.

## Connection, cost and results

Use only connected PiAPI MCP tools and their current schemas. If missing, ask the user to connect PiAPI in the plugin Connectors tab and complete OAuth; in Claude Code use /mcp. Never ask for passwords or API keys in chat.

Use list_models when model availability or pricing is needed. For price-only requests use quote_charge with the intended tool and arguments, without generating. If the user wants price approval first, show the quote and wait. Respect the user's scope and budget. Generation spends PiAPI balance; the account policy may allow immediate execution. If a tool requires approval, show its price and approval link, then resume only after approval with the same arguments and quote_id.

Use supported user-provided attachments or URLs. Do not invent media URLs, send unrelated conversation data, or assume local paths are accessible to the server. Ask for an accessible reference when required.

Keep the task_id and use get_task to track unfinished work. Never resubmit a paid generation merely to poll it. Report failures honestly and get authorization before a new paid retry. Show actual previews and download links returned by the tools; a task ID alone is not a completed result.
