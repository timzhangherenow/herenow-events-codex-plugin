# HereNow.events for Codex

Create, refine, publish, and manage HereNow.events activities directly from Codex. The plugin connects to the hosted HereNow.events MCP service through OAuth, creates new activities as drafts, and requires explicit confirmation before publishing.

## Install

Add the public HereNow.events marketplace:

```powershell
codex plugin marketplace add timzhangherenow/herenow-events-codex-plugin --ref main
```

Then restart the ChatGPT desktop app, open **Plugins**, select **HereNow.events**, and choose **Install**. When prompted, connect your HereNow.events account in the browser.

No API token, local server, or HereNow.events source checkout is required.

## Included capabilities

- Turn a natural-language idea into an editable event proposal.
- Create events as drafts and update their details.
- Publish only after explicit confirmation.
- List and inspect events owned by the connected account.
- Review registrations with privacy-aware defaults.

Payment, refund, payout, cancellation, attendee messaging, check-in, deletion, and administrator operations are intentionally outside the current plugin scope.

## Security

This repository contains only the Codex plugin package, public skill instructions, brand assets, and the public MCP endpoint configuration. It does not contain HereNow.events application source code, credentials, API keys, or customer data.

- Website: https://herenow.events/codex
- Support: support@herenow.events
- Privacy: https://herenow.events/privacy
- Terms: https://herenow.events/terms

## License

MIT
