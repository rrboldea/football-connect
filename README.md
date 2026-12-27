# Connect 4 Online

Two-player Connect 4 in the browser. One player creates a room, the other joins with the 5-character code or the invite link.

## Host on GitHub Pages

1. Create a public repository and upload `index.html` to its root.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. After a minute or two the game is at `https://<username>.github.io/<repository>/`.

## How it works

- Moves travel directly between the two browsers (WebRTC). [PeerJS](https://peerjs.com)'s free public server is only used to connect them.
- The room creator's browser holds the game. If they close or reload the page, the room ends.
- Some strict networks (certain mobile carriers, company firewalls) block direct connections. Fixing that needs a TURN server, set through `window.PEER_OPTIONS`.
