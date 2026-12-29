# minetest-wasm-build

The browser launcher for Plextoria. It loads Minetest 5.4.1 compiled to WebAssembly, signs the player in, and connects them to a world with no download or install.

> **Status:** Plextoria's servers are offline. This code is published for reference and is not actively maintained.

Built on [paradust7's minetest-wasm](https://github.com/paradust7/minetest-wasm), which does the hard work of running Minetest in a browser.

## What's in this repo

| File | Purpose |
|------|---------|
| `index.html` | Plextoria's launch page: loading progress, sign-in and auto-connect |
| `launcher.js` | Loads the WebAssembly module and asset packs, and manages the canvas and launch arguments |

**The compiled client is not included.** To run this you also need these files, which come from building minetest-wasm:

- `minetest.js`
- `minetest.wasm`
- `minetest.worker.js`
- `packs/`

The client and server versions need to match. Plextoria used 5.4.1 for both.

## How a player joins

1. The player clicks Play on the website, which creates a one-time play token.
2. The website opens this page with the world's address, the username and the token:
   ```
   ?address=192.168.0.2&port=30001&name=USERNAME&password=PLAY_TOKEN
   ```
3. Once the client has loaded, the page exchanges the token for the player's game password.
4. The game launches and connects through [minetest-wasm-proxy](https://github.com/CarbonDiox/minetest-wasm-proxy).

The token keeps the real password out of the link. The address is a virtual IP that the proxy maps to a real server.

The page needs `address` and `port` to start a game. Without them it loads the client but does not launch.

## Running your own

1. Build [minetest-wasm](https://github.com/paradust7/minetest-wasm) and copy the files listed above next to `index.html`.
2. In `index.html`, replace the two hardcoded services with your own:
   - `wss://game.plextoria.com/proxy` (appears twice), the WebSocket proxy
   - `https://plextoria.com/api/play-token/redeem`, the token exchange
3. Serve the folder from the root of a domain over HTTPS. The client uses threads, so browsers also require these headers:
   ```
   Cross-Origin-Opener-Policy: same-origin
   Cross-Origin-Embedder-Policy: require-corp
   ```

Your token endpoint receives `{ "token", "username" }` as JSON and should return `{ "password" }`. If it is on a different domain, it must allow requests from this page with CORS.

## Related repos

- [plextoria](https://github.com/CarbonDiox/plextoria): website and API
- [minetest-wasm-proxy](https://github.com/CarbonDiox/minetest-wasm-proxy): connects browsers to game servers
- [minetest-orchestrator](https://github.com/CarbonDiox/minetest-orchestrator): starts and stops game servers
- [plextoria-core](https://github.com/CarbonDiox/plextoria-core): Lua mod loaded in every world
