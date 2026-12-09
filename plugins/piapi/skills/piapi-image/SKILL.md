---
name: piapi-image
description: "Create or edit images with PiAPI from text or reference images."
---

# piapi-image

Use create_image. Preserve the requested subject, style, composition and reference identity. Omit model for the server default unless the user requests a model or selection criterion. Quote using quote_charge with tool create_image and the same intended arguments.

## Connection, cost and results

Use only connected PiAPI MCP tools and their current schemas. If missing, ask the user to connect PiAPI in the plugin Connectors tab and complete OAuth; in Claude Code use /mcp. Never ask for passwords or API keys in chat.

Use list_models when model availability or pricing is needed. For price-only requests use quote_charge with the intended tool and arguments, without generating. If the user wants price approval first, show the quote and wait. Respect the user's scope and budget. Generation spends PiAPI balance; the account policy may allow immediate execution. If a tool requires approval, show its price and approval link, then resume only after approval with the same arguments and quote_id.

Use supported user-provided attachments or URLs. Do not invent media URLs, send unrelated conversation data, or assume local paths are accessible to the server. Ask for an accessible reference when required.

Keep the task_id and use get_task to track unfinished work. Never resubmit a paid generation merely to poll it. Report failures honestly and get authorization before a new paid retry. Show actual previews and download links returned by the tools; a task ID alone is not a completed result.
