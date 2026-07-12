# HereNow.events for Codex

Create, refine, publish, and manage HereNow.events activities directly from Codex. The plugin connects to the hosted HereNow.events MCP service through OAuth, creates new activities as drafts, and requires explicit confirmation before publishing.

## Install

Add the public HereNow.events marketplace:

```powershell
codex plugin marketplace add timzhangherenow/herenow-events-codex-plugin --ref main
```

Open a new Codex task after running the command. HereNow.events installs automatically, while your existing tasks can stay open. The first time you ask Codex to use HereNow.events, choose **Connect**, sign in in your browser, and approve access.

No API token, local server, or HereNow.events source checkout is required. A restart is only a fallback for older desktop builds that do not refresh the marketplace immediately; it is not part of the normal installation flow.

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
