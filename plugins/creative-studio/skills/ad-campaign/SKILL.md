---
name: ad-campaign
description: "Use when the user wants coordinated product ads for square, vertical and landscape placements with their brand, headline and call to action."
---

# Advertising asset set

Set `workflow` to `ad_campaign`. Collect brand, headline, cta and hex color. Produce three backgrounds (1:1, 9:16, 16:9). Text is applied by the export renderer, not generated into the background. The preview is the source image; the downloadable PNG has the text layout. Copy is fixed in the saved brief; create a new brief if the campaign copy must change.

## Connection and inputs
Use the connected `piapi-creative` server and its actual schemas. If unavailable, ask the user to connect their PiAPI account through `/mcp`; never ask for passwords or API keys. This development plugin requires the Creative Studio backend to be deployed before it can connect.

Use a user-provided public HTTPS product photo or an existing PiAPI result URL. Chat attachments and local paths are not automatically uploaded. Direct users to the Creative Studio web page to upload a photo. Confirm the product benefit, style and copy; do not invent claims or permission to use third-party media. These workflows use third-party image/video models through PiAPI, not a user's upstream provider account.

## Production sequence
1. First use `list_creative_projects` when resuming existing work, then `get_creative_project`; never create a replacement project merely because a response was lost.
2. Create a plan with `create_creative_project`, the workflow below, product, selling_point, source_url and a stable unique request_id. Reuse the same request_id and arguments on transport retries. Show the three planned deliverables and offer changes before spending.
3. Use `quote_creative_project` to show the USD estimate for the requested items. This is free and creates no approvals. Respect the user's total budget.
4. Call `prepare_creative_item` only for the items the user wants. Show each exact quoted price and approval_url. Every generation requires the user's PiAPI approval, even on automatic-spending accounts. Never approve on their behalf.
5. After the user says they approved, call `generate_creative_item` for that exact project/item. Retrying the same item returns its saved task; do not create another project or revision to retry.
6. Poll `get_creative_project` at a reasonable interval. Only a completed revision with result URLs is ready. Show original links exactly as returned and ask the user to inspect product identity and claims.
7. For a requested targeted change, use `revise_creative_item` on that one item with a stable new request_id and concrete direction. Keep the other items. Quote and approve the new revision before generation. Prior versions remain saved.
8. Once all active items are complete, use `export_creative_project`. Share the returned web link: the user renders/downloads branded files there. Source URLs are not proof that branded exports or a joined film have already rendered.

## Recovery and scope
- approval_pending: wait and show the existing link. approval_denied: stop; do not automatically request another approval. Only an explicit new user request can justify a new revision.
- quote_expired or quote_used: the item returns to planning; prepare a fresh price and obtain fresh approval before retrying.
- connection_mismatch: return to the connection that prepared the item. Do not bypass with a new project.
- submission_unknown: never submit another item/revision as a retry. Read the existing project and use the returned task-history link; the existing operation may have charged.
- insufficient_credits or spend_limit_exceeded: explain and stop. No purchase or top-up tool is provided.
- result_missing or status errors: refresh the existing project or report the missing output. Do not claim success or regenerate automatically.
- Failed tasks need an explicit user request for a paid retry. Content-policy rejections must not be worked around with a different model.
- This surface has no raw model selector, music, speech cloning, face replacement or arbitrary generation tools. Do not route to another installed PiAPI plugin to bypass this workflow or its approvals.
- Do not claim directory approval, provider resale permission or guaranteed brand fidelity.
