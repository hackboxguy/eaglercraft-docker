# Eaglercraft Docker - Project Conventions

## Project Purpose
Docker build framework for self-contained EaglercraftX 1.8.8 servers. Runs browser-based
Minecraft 1.8.8 without accounts or installations. Designed for offline home/family gaming.

## Architecture
Single Docker container running 2 supervised services on 1 exposed port:
```
Browser :8081 -> BungeeCord (EaglerWeb) -> EaglercraftX 1.8 Web Client
Browser :8081/wasm/ -> BungeeCord (EaglerWeb) -> EaglercraftX 1.8 WASM-GC Web Client (faster, Chrome/Edge)
Browser :8081/112/ -> BungeeCord (EaglerWeb) -> Eaglercraft 1.12.2 Web Client
Game    :8081 -> BungeeCord (EaglerXServer) -> PandaSpigot 1.8.8 + ViaVersion :25565 (internal)
```

## Component Versions
| Component        | Version              | Source                                                                                      |
|------------------|----------------------|---------------------------------------------------------------------------------------------|
| Base Image       | Ubuntu 22.04         | Docker Hub                                                                                  |
| Java             | OpenJDK 17           | Ubuntu repos                                                                                |
| PandaSpigot      | 1.8.8 (latest build) | https://downloads.hpfxd.com/v2/projects/pandaspigot/versions/1.8.8/builds/latest/downloads/paperclip |
| BungeeCord       | Latest               | https://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/artifact/bootstrap/target/BungeeCord.jar |
| EaglerXServer    | v1.1.1 (build arg `EAGLERXSERVER_VERSION`) | https://github.com/lax1dude/eaglerxserver/releases/download/v1.1.1/EaglerXServer.jar |
| EaglerWeb        | v1.1.1 (same release)  | https://github.com/lax1dude/eaglerxserver/releases/download/v1.1.1/EaglerWeb.jar     |
| Web Client       | EaglercraftX 1.8 u53 | GitHub mirrors with pre-built files (catfoolyou/EaglerX-Client etc.)                        |
| Web Client WASM  | EaglercraftX 1.8 WASM-GC (build args `CLIENTWASM_REPO`/`CLIENTWASM_COMMIT`, pinned) | https://github.com/catfoolyou/EaglerX-Client (`web_wasm`) |
| Web Client 1.12  | Eaglercraft 1.12.2 u3 (build args `CLIENT112_REPO`/`CLIENT112_COMMIT`, pinned) | https://github.com/JessePinkman27/eaglercraft-1.12.2 (`web/js`) |
| ViaVersion       | 5.13.0 (build arg `VIAVERSION_VERSION`) | https://github.com/ViaVersion/ViaVersion/releases |

## Port Mapping
- **8081** (exposed): BungeeCord listener - serves both web client (HTTP) and game (WebSocket)
- **25565** (internal only): PandaSpigot backend server

## Container Directory Structure
```
/opt/eaglercraft/
  spigot/                   PandaSpigot server
    PandaSpigot.jar
    server.properties
    spigot.yml
    eula.txt
    world -> ../worlds/world        (symlink)
    world_nether -> ../worlds/world_nether
    world_the_end -> ../worlds/world_the_end
  bungee/                   BungeeCord proxy
    BungeeCord.jar
    config.yml
    plugins/
      EaglercraftXServer.jar        (downloaded as EaglerXServer.jar)
      EaglerWeb.jar
      EaglercraftXServer/           Plugin data dir (note: full name, NOT EaglerXServer)
        listeners.yml
        settings.yml
      EaglerWeb/
        settings.json
        web/                        Web client files
          index.html
          classes.js (~22MB)
          assets.epk (~7MB)
          lang/
          favicon.png
          wasm/                     EaglercraftX 1.8 WASM-GC client (bootstrap.js, assets.epw ~11MB)
          112/                      Eaglercraft 1.12.2 client (classes.js ~60MB, assets.epk ~15MB)
  worlds/                   Persistent volume
  logs/                     Persistent volume
  scripts/
    start-services.sh
    health-check.sh
    console.py                Send console commands (supervisor XML-RPC), run as root
    startup-commands.txt      Console commands applied on every start (e.g. LuckPerms grants)
```

## Important Notes
- The EaglerXServer plugin data directory is named `EaglercraftXServer/` (full name),
  NOT `EaglerXServer/`. Config files must go in the full-name directory.
- PandaSpigot uses a paperclip launcher that patches itself on first run. The Dockerfile
  runs `--initSettings` during build to complete patching before runtime.
- The eaglercraft user must have UID 1000 to match volume ownership from the init container.
- Web client repos must contain PRE-BUILT files (classes.js, assets.epk). Source-only repos
  (like 3kh0/eaglercraft-1.8) will NOT work.

## Build & Test Commands
```bash
docker build -t eaglercraftx-server:local .          # Build image
docker-compose up -d                                  # Start server
docker-compose ps                                     # Check health
docker-compose logs -f eaglercraft                    # View logs
docker-compose down                                   # Stop server
curl -I http://localhost:8081                          # Test web client
```

## Key Config Files (inside container)
- `spigot/server.properties` - server-port=25565, online-mode=false
- `spigot/spigot.yml` - bungeecord: true
- `bungee/config.yml` - listener on 0.0.0.0:8081, server lobby -> localhost:25565
- `bungee/plugins/EaglercraftXServer/listeners.yml` - inject_address: "0.0.0.0:8081"
- `bungee/plugins/EaglerWeb/settings.json` - document_root: "web"

## Process Management
Supervisord manages 2 services:
1. **spigot** (autostart=true) - `java -Xmx1024M -jar PandaSpigot.jar nogui`
2. **bungee** (autostart=false) - `java -Xmx512M -jar BungeeCord.jar` (started after spigot is ready)

## Upgrade Notes
- On BungeeCord, EaglerXServer reads `.yml` config files (CONFIG.md upstream labels them `.cfg`).
  On first start the plugin merges our minimal files with its full defaults ("Config file was updated").
- Upgrade EaglerXServer/EaglerWeb with `docker build --build-arg EAGLERXSERVER_VERSION=vX.Y.Z .`
- LuckPerms download URLs are build-numbered and old ones 404; get the current one from
  https://metadata.luckperms.net/data/all (`downloads.bukkit`).
- "Could not load server icon: server-icon.png" at bungee startup is harmless (no 64x64 icon shipped).
- The mirror's index.html ships with no servers; the builder stage injects a "Home Server" entry
  (address = ws(s):// + window.location.host) into `servers: [`. Build fails if the injection marker is missing.
- 1.12.2 support = ViaVersion on PandaSpigot (newer client -> older server; ViaBackwards is NOT needed)
  + the 1.12.2 client at /112/. Its index.html gets the Home Server entry and `worldsDB: "worlds112"`
  so its singleplayer saves don't collide with the 1.8 client's in the same browser origin.
- EaglerWeb indexes files at startup: files added to web/ at runtime 404 until bungee restarts.
- EaglerWeb rate-limits bursts of HTTP requests (curl returns 000); pause between test requests.
- The WASM-GC 1.8 client at /wasm/ keeps `worldsDB: "worlds"`, so it shares singleplayer saves with
  the JS 1.8 client. Headless test (SwiftShader, same spot): JS 19 fps vs WASM 36 fps.
- Op status lives in spigot/ops.json inside the container (not a volume): recreating the container drops it.
- Send console commands: `docker exec eaglercraftx-server python3 /opt/eaglercraft/scripts/console.py "list"`
  (output goes to logs/spigot.log).
- LuckPerms data (H2) lives inside the container, not a volume. Permanent permission grants belong in
  `scripts/startup-commands.txt` (Dockerfile), which start-services.sh sends after "Done (" appears
  in the spigot log. LuckPerms `permission set` is idempotent ("already has ... set").
- Only `op` a player while they are ONLINE: opping an offline name in offline mode resolves to the
  Mojang account's UUID, not the player's offline UUID, so the op silently doesn't apply.
- Graceful shutdown: start-services.sh (PID 1) traps TERM/INT and stops bungee, then spigot (whose
  shutdown hook saves worlds), then supervisord. Without the trap, PID 1 ignores SIGTERM and Docker
  SIGKILLs after the grace period, losing everything since the last autosave. compose sets
  `stop_grace_period: 90s`; supervisor `stopwaitsecs` is 60 (spigot) / 20 (bungee). Spigot's own
  "Saving worlds" log lines are lost on SIGTERM (log4j shuts down first) but the save does happen:
  verified with setblock -> docker stop -> restart -> testforblock (and docker kill as control).
