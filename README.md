# Porch

A private one-to-one video call in the browser. No accounts, no install, no server of your own. One person opens the page, sends the link, the other opens it, and the call connects.

## How it works

- **Media** — WebRTC, browser to browser. Audio and video never touch a server; they go directly between the two machines and are encrypted end to end by the protocol.
- **Signaling** — the free public [PeerJS](https://peerjs.com) broker relays the connection handshake (SDP offers, ICE candidates). It sees who is connecting, not what you say.
- **NAT traversal** — Google's public STUN servers only; there is currently no TURN relay. STUN finds a direct path when both routers cooperate, which covers most home-to-home calls. Behind a symmetric NAT, a VPN, a corporate firewall, or some mobile carriers there is no direct path at all, and without a relay the call negotiates successfully and then carries no media. See *No relay* under Known rough edges.

Whoever opens the room first claims the "host" ID on the broker. The second person's registration is rejected as a duplicate, which is the signal to flip to "guest" and dial the host. The guest re-dials every four seconds until answered, so it doesn't matter who arrives first.

## Deploy it

### GitHub + Cloudflare Pages

1. Create a new repo on GitHub (public or private, either works) and push these two files to it:

   ```bash
   git init
   git add index.html README.md
   git commit -m "Porch: two-person video call"
   git branch -M main
   git remote add origin git@github.com:YOUR-USERNAME/porch.git
   git push -u origin main
   ```

2. Go to **dash.cloudflare.com → Workers & Pages → Create → Pages → Connect to Git**, pick the repo.
3. Leave the build command empty and set the output directory to `/` (it's a static file, there's nothing to build).
4. Deploy. You get `https://porch-xyz.pages.dev`.

### Or GitHub Pages

Push the repo, then **Settings → Pages → Source: Deploy from a branch → main / (root)**. You get `https://YOUR-USERNAME.github.io/porch/`.

Either host gives you HTTPS automatically, which is mandatory — browsers refuse camera access on plain HTTP.

### Custom domain

Optional. Both hosts let you point a domain at the deployment from their dashboard; Cloudflare's is one dropdown if the domain is already on Cloudflare.

## Using it

1. Open the URL, click **Start a call**, allow camera and microphone.
2. Click **Copy link** and send it to the other person however you like.
3. They open it and click **Join call**. Connection takes a few seconds.

The room code lives in the URL fragment (`#abc12xyz`), which never leaves the browser — it isn't sent to the web server in the HTTP request. Anyone with the link can join, so treat the link as the password. Codes are 8 random characters from a 31-letter alphabet, about 40 bits, which is far beyond guessable for casual use.

Rooms aren't stored anywhere, so a link works as long as you keep it: save one as a bookmark or home-screen icon and the same two people can meet there every time. Hanging up keeps the code and returns to that room's "Join the call" screen. For a permanent link, use a longer random code (letters and digits only — PeerJS rejects spaces and most symbols), since a memorable one like `#mom` is guessable by anyone on the shared broker.

## Known rough edges

**Refreshing as the host.** If the host reloads the page, the broker may still be holding the old host ID for a few seconds. The reloaded tab sees the ID as taken, becomes a guest, and dials a host that no longer exists. Wait about 10 seconds and reload again, or have both people reload.

**The public broker.** PeerJS's free cloud broker is a shared service with no uptime guarantee. If calls suddenly stop connecting and everything else looks fine, that's the first suspect. Running your own is about 40 lines of Node (`peer` npm package) on Fly.io or a small VPS, and you'd then pass `{ host, port, path, secure: true }` into the `new Peer()` options.

**No relay.** Porch used Metered's shared Open Relay as a TURN fallback until November 2026, when it stopped working: `openrelay.metered.ca` now resolves to `192.0.2.1`, an unroutable documentation address, from every public resolver, and no TURN request to it gets an answer. The entries were removed. Calls that need a relay (office or hotel Wi-Fi, VPNs, some mobile carriers) will connect and then show black video with no sound. To fix that, get your own TURN service — for example Cloudflare's TURN (credentials minted by a small Worker so the API key stays secret) or a personal Metered account — and add its entries to the `ICE` object at the top of the script in `index.html`. The comment above it shows the shape. Relayed media stays end-to-end encrypted; the relay forwards ciphertext.

**Safari.** Works, but it re-asks for camera permission more often than Chrome and is stricter about autoplay. The `playsinline` attributes and the `play()` nudge in the stream handler are there for it.

**Two people only.** The host/guest ID scheme is deliberately two-slot. A third person joining an occupied room is told the call is full.

## Changing things

Everything is in `index.html` — no build step, no dependencies beyond the PeerJS script tag. Edit, commit, push; the host redeploys on its own.
