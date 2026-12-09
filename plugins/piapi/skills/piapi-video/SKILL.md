---
name: piapi-video
description: "Creates videos with PiAPI from text, first and last frames or reference media, and applies Kling effects, motion transfer, talking avatars, sound effects and lip sync. Use when the user asks PiAPI for a video or for one of these video operations."
---

# PiAPI video

Choose the tool from the request, then follow its current schema for required fields, durations, resolutions and aspect ratios.

- Ordinary video: `create_seedance_video` (`prompt` and `mode` required: `text_to_video`, `first_last_frames` or `omni_reference`). Leave out `model` to use the default (Seedance 2.5) unless the user asks for another.
- A named model: `create_kling_video` (`version` and `prompt`; version 2.1 needs a first-frame image), `create_kling4_omni_video` (Kling 4.0 with reference images, videos or audio; `version`, `prompt` and `duration`), `create_hailuo_video` (6 or 10 seconds), or `create_h3_video` (MiniMax H3, 5 to 15 seconds).
- `animate_kling_effect`: a named effect applied to a photo.
- `transfer_kling_motion`: animates the person in a photo with movement from a clip or a preset.
- `create_kling_avatar`: makes the person in a photo speak or sing to supplied audio.
- `kling_sound_or_lip_sync`: sound effects from a description, or lip sync of a video to supplied speech.
- When reference video or audio is supplied, the price depends on its length: state it in `billable_media_seconds`. If unknown, ask the user; Kling 4.0 Omni otherwise quotes the maximum.
- These tools can't cut, join or edit existing videos beyond the operations listed here. Don't claim otherwise.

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
