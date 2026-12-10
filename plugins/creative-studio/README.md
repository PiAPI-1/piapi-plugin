# PiAPI Creative Studio (development)

Three product-focused production workflows: product photography, coordinated advertising images, and short product films. The plugin uses the user's PiAPI account and balance. It is not approved by Anthropic and has not been submitted as this new product.

This branch contains a development plugin; the `/mcp/creative` backend and `/mcp/creative-studio` web app must be deployed and verified before installation works against production. The existing PiAPI plugin remains unchanged. This plugin is intentionally not added to the public marketplace index until deployment is accepted.

## Test locally

Use `claude plugin validate plugins/creative-studio` to inspect the package. Load the plugin directory with your Claude Code plugin-directory option in an isolated configuration. For a local mock server, point a temporary copy of `.mcp.json` to its localhost `/mcp/creative` endpoint; do not commit that override. Sign in through PiAPI OAuth for a deployed real account; never paste credentials into the conversation.

## Workflows and outputs

- Product photography: hero, detail and lifestyle images, individually exported as PNGs.
- Advertising assets: three aspect ratios with supplied brand, headline and CTA applied during PNG export.
- Product film: three five-second shots joined with titles and a two-second brand end card, exported as a silent MP4.

Projects and versions persist per PiAPI account and member. Plans and cost previews are free. Each item requires explicit approval on PiAPI before paid generation, even with automatic spending enabled. A retry of an approved item uses the saved task. Targeted revisions preserve the other items and require new approval.

Public HTTPS input photos or uploads through the web app are supported. Chat attachments do not upload automatically. Finished source assets can be opened directly. Branded outputs are rendered and downloaded from the web app; the plugin never claims a completed export merely because source tasks finished.

## Providers and review status

The implementation uses Seedream 5 Pro and Seedance 2.5 through PiAPI. Users connect to PiAPI; they do not connect upstream provider accounts. A workflow interface does not itself resolve a directory rejection about provider authorization. Provider route ownership, applicable terms and distribution permission still require verification before any resubmission. No approval or upstream permission is claimed.

## License and support

MIT applies to the plugin code and skills, not to API services, upstream models or generated assets. Paid generation remains subject to PiAPI terms. Support: contact@piapi.ai. See the manifest for privacy and terms links.
