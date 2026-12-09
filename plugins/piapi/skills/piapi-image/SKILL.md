---
name: piapi-image
description: "Creates or edits images with PiAPI from a text description or a reference image link. Use when the user asks PiAPI for a picture, illustration, photo or poster, or for an edit to an existing image."
---

# PiAPI images

Use `create_image`. `prompt` is required.

- Leave out `model` to use the default (Seedream 5 Pro), unless the user names a model or a criterion such as the lowest price; then pick from the `model` choices in the schema, using `list_models` for prices.
- Optional: `aspect_ratio` (1:1, 16:9 or 9:16) and `resolution` (1K to 4K, where the model supports it).
- To edit, pass the image in `reference_url` as a public HTTPS link or an earlier PiAPI result link.
- Keep the requested subject, style, composition and the identity of any reference.
- `create_image` may already return progress or the finished image; otherwise follow the task with `get_task`. Set `attach_image` only when the user explicitly asks for the image as a file attachment.

## Connection

Use only the connected PiAPI tools and their current schemas. If they are missing or a call says authorization expired, ask the user to connect or reconnect PiAPI and sign in through the browser (in Claude Code: run `/mcp`, choose the PiAPI server, sign in). Never ask for passwords, API keys or tokens in chat.

## Price, approval and spending

- Every creation tool spends the user's PiAPI balance. If the account's spending settings allow it, a creation call without `quote_id` can start and charge at once. So never call a creation tool just to find out the price.
- For a price, or before any creation when the user gave a budget, asked to see the price first, or asked for several outputs: call the creation tool with `price_only: true` (or `quote_charge` with `tool` and `arguments`). This creates and charges nothing. Show the US dollar price, add up all outputs, and wait if the user wanted to decide first. Never go over a stated budget.
- `approval_required`: show `price_text` and the `approval_url` as a clickable link, and stop. You cannot approve on the user's behalf. Only after the user says they approved, call the same tool again with exactly the same arguments plus the `quote_id`. Any other change needs a new price and a new approval.
- If `approval_required` carries `previous_request`, an identical request was already sent. Check its `task_id` with `get_task` instead. Ask the user for approval again only if they want another copy.
- `approval_pending`: the user has not approved yet; show the link again. `approval_denied`: the user declined; do not resubmit. `quote_expired`, `quote_used`, `quote_mismatch` or `quote_not_found`: get a new price and a new approval.
- `spend_limit_exceeded`: the daily assistant limit would be passed. `insufficient_credits`: the balance is too low. Say so, show the links returned, and stop. This plugin cannot buy or top up credits, and never starts a checkout.
- Where a tool asks for `billable_media_seconds`, give the true length of the supplied media. Never understate it to lower the price.

## Running tasks and avoiding duplicate charges

- Keep each `task_id`. Track progress only with `get_task`. It waits briefly, so call it again only while the task is still running, and don't loop on it rapidly.
- Never send a creation request again to check on it or because a reply was slow. Sending the same approved `quote_id` again returns the existing task without a new charge. A new request without `quote_id` is a new charge.
- `submission_unknown`: the request may have been accepted and charged. Don't send it again; check the `task_id` with `get_task` or point the user to the task history link.
- If a task fails or a tool returns `content_rejected`, `upstream_rejected` or `invalid_argument`, explain the error honestly. Change arguments only for an invalid input, and ask before any new paid attempt. After a content rejection, don't suggest a less restricted model. Decline explicit adult content.

## Media inputs and results

- Pass input media as public HTTPS links: an address the user gives, or a result link returned earlier by PiAPI. Files attached in this chat, and local paths, can't be sent to PiAPI; ask for a link instead. Never invent media links, and send only what the request needs.
- Show the finished preview and the result and download links exactly as `get_task` returns them, including a clickable link to the original file. A task ID alone is not a finished result.
