# BEAR BOMBZ online server

Colyseus 0.16 (open source) room server for the online preview. `index.js` is a bundled build of the private source
(`game/server/src` + shared game logic). Render: build `cd server && npm ci`, start `cd server && node index.js`.
Health check: `/healthz`. Env: `PORT`, `ALLOWED_ORIGINS` (default https://phatanimal.github.io + localhost).
