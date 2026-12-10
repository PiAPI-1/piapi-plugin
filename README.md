# PiAPI plugins for Claude

For product photography, coordinated ad images and short product films, install **[PiAPI Creative Studio](plugins/creative-studio/README.md)** in Claude Code:

```text
/plugin marketplace add PiAPI-1/piapi-plugin
/plugin install piapi-creative-studio@piapi-plugins
```

Run `/mcp` to sign in to PiAPI. Ask Claude to plan a product shoot and show the price. You approve each paid generation on PiAPI.

## General media plugin

The PiAPI plugin lets Claude create and edit images, and create videos, music and 3D models with your PiAPI account. It connects to PiAPI's hosted MCP server at `https://piapi.ai/mcp/studio` and adds skills that tell Claude how to use those tools safely.

This repository is not listed in, or approved for, the Anthropic plugin directory.

## Install in Claude Code

```text
/plugin marketplace add PiAPI-1/piapi-plugin
/plugin install piapi@piapi-plugins
```

Then run `/mcp`, choose the PiAPI server and sign in through the browser. You need a PiAPI account with balance for paid creations. No API key is needed, and none belongs in this repository.

Other Claude apps that support custom plugin marketplaces can add this repository's URL. Availability depends on the app and on your workspace's policy.

## What it can do

| Media | Tools |
| --- | --- |
| Images | `create_image`: create from text, or edit an image given as a link |
| Video | `create_seedance_video`, `create_kling_video`, `create_kling4_omni_video`, `create_hailuo_video`, `create_h3_video`, `animate_kling_effect`, `transfer_kling_motion`, `create_kling_avatar`, `kling_sound_or_lip_sync` |
| Music | `create_audio`, `edit_or_extend_music` |
| 3D | `process_3d`: a GLB model from an image link or text |
| Account | `get_account_summary`, `list_models`, `quote_charge`, `get_task` |

Input media must be public HTTPS links or earlier PiAPI results; files attached in the chat are not sent to PiAPI. Explicit adult content is declined. There are no speech or voice-cloning tools.

## Spending

Every creation uses your PiAPI balance. Claude can show the price first without creating anything. Depending on your PiAPI spending settings, a request either starts at once or waits until you approve the price on piapi.ai; Claude cannot approve for you. A daily limit for assistants applies. Sending an approved request again returns the same task instead of charging again. Credits cannot be bought through Claude.

Try: "How much would a square watercolor picture of a mountain lake cost with PiAPI? Don't create it yet."

## Repository layout

- `.claude-plugin/marketplace.json`: marketplace index.
- `plugins/piapi/.claude-plugin/plugin.json`: plugin manifest, including the documentation, support, privacy policy and terms links used for directory listings.
- `plugins/piapi/.mcp.json`: the remote MCP server.
- `plugins/piapi/skills/`: one skill for general requests and one each for images, video, music and 3D.

## Validation

```sh
claude plugin validate ./plugins/piapi
claude plugin validate .
```

The validator warns that Claude Code ignores `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl`. That is expected: the directory reads these fields at submission.

[Guide](https://piapi.ai/mcp/guide) · [Privacy policy](https://piapi.ai/privacy-policy) · [Terms](https://piapi.ai/terms-and-conditions) · Contact: contact@piapi.ai

## Creative Studio

Install `piapi-creative-studio@piapi-plugins` from this marketplace for product photography, advertising assets and short product films. [Installation and workflow guide](plugins/creative-studio/README.md).
