# P2P File Transfer

Send files and text messages straight from one browser to another — no account, no upload, no server holding your file.

**Live app: [https://p2p-file-transfer-dod.pages.dev/](https://p2p-file-transfer-dod.pages.dev/)**

Start a session, share the link or QR code with the other device, and the file goes over WebRTC (data channel) using Trystero's Nostr strategy for signalling only.

## Features

- Start a peer session with a copyable link and QR code
- Connect by nearby discovery, a short join code, or a pasted ID/link
- Incoming connections arrive as requests — nothing flows until you accept
- Send one file at a time with real progress, or a text message that lands on the other phone's clipboard
- Multiple simultaneous connections
- Transfer history, installable as a PWA

## Stack

React 19 + TypeScript + Vite, Redux Toolkit, Ant Design 6, Trystero 0.26.

## Development

```bash
pnpm install
pnpm start    # dev server
pnpm build    # production build to dist/
pnpm preview  # preview the build
```

## Deployment

Production is hosted on Cloudflare Pages. The GitHub Pages workflow in `.github/workflows/deploy.yml` is legacy and its output is frozen at an earlier build — use the Cloudflare URL above.
