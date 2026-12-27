# X4MP 0.2.6 — Co-op multiplayer mod for X4: Foundations

> The goal: play co-op with a friend **scenario by scenario**, like the official *X4: Timelines* DLC.
> Current version **0.2.6 (r66)**: two-player co-op is playable, starting with the scenario **"Break the Monopoly"** (`X4MP：打破垄断`, 196 ships).

Unofficial fan project — not affiliated with, endorsed by or supported by Egosoft. Requires a legit copy of **X4: Foundations 9.00 (build 611726)** on both machines.

## Download

- Recommended: from [Releases](../../releases) → `X4MP-0.2.6.zip`
- Or the [`X4MP-0.2.6.zip`](X4MP-0.2.6.zip) in this repository
- Checksum: MD5 of `extensions/x4mp_native/native/x4mp_native.dll` is `8a5cf3f5b0149dc762b86863113c7ea2` (r66)

## Install

1. Unzip `X4MP-0.2.6.zip`.
2. Copy the four folders under `extensions/` into your game's `extensions/` folder (Steam: `...\steamapps\common\X4 Foundations\extensions\`):
   - `x4mp_native` — core: network + native logic + UI scripts
   - `x4native` — underlying native extension framework
   - `x4mp_test` — test-world scripts
   - `x4mp_campaigns` — campaign scenarios
3. **Both machines must install the exact same version.** Mixed versions drop packets.
4. The pack contains an unsigned native DLL and scripts; antivirus software may flag them heuristically — allow them or whitelist the folder.

## How to play together (小蓝盾 / Radmin LAN virtual LAN)

Prerequisite: both machines can run X4: Foundations 9.00 and have the same X4MP 0.2.6 installed.

### 1. Join a virtual LAN

Install **Radmin LAN** (Chinese name: **小蓝盾**; the one-click script in this pack is named "小蓝盾").
One player **creates a network**, the other player **joins** it. Each machine then gets a virtual network IP (typically `26.x.x.x`).
**The virtual IP of the player who created the network (the host) is the IP the client will enter in step 3.**

### 2. Start the host

Double-click `tools\联机脚本\一键小蓝盾_VPN联机.bat` → choose **1** (I am the host).
The script writes the host config (`%TEMP%\X4MP\config.txt`: `mode=host`, `port=42069`) and launches X4 through Steam. Tell the client your virtual IP.

### 3. Start the client

Run the same `一键小蓝盾_VPN联机.bat` → choose **2** (I am the client) → enter the host's virtual IP.
The script writes the client config (`mode=client`, `address=<host IP>`, `port=42069`) and launches X4.

### 4. Start the scenario

- **Host**: New Game → pick **`X4MP：打破垄断`** ("X4MP: Break the Monopoly")
- **Client**: New Game → pick **`X4MP：打破垄断（玩家二）`** ("X4MP: Break the Monopoly — Player 2")
- Loading will hitch for a moment; **once the scene is built, you are connected.**

### Notes

- Allow **UDP 42069** through Windows Firewall.
- Use a new gamestart / test save, not your normal save.
- Scenario entries are shown in Chinese in-game even on English clients; match them by the names above.
- The pack also includes one-click scripts for Porthole (free Steam app 4963920) — see `tools\联机脚本\一键联机脚本_使用说明.txt` — and local double-instance test scripts in `tools\双开\`.

### What you'll see once connected

- Both sides are in the same battle: the same ships and the same outcome — who attacks whom, who dies and who wins is decided by the host.
- Orders you give on the client (right-click / panels) are sent to the host, really executed by the host's engine, and the order status is shown back in the client UI.
- You can teleport onto a player-faction NPC ship to take it over (host and client are mutually exclusive); your old flagship stays behind as a normal NPC and does not disappear.

## How it works

### In one sentence

**The host runs the real game; the client performs a puppet show.**

The host runs the full vanilla X4 engine — AI, ship movement, combat, orders, damage, stations and economy are all simulated by vanilla logic. The host is the single authority.

The client's local X4 still renders visuals, physics, effects and UI, but NPC ships on the client have their AI disabled and do not run local orders. Their position, orientation, hull/shield and order display are sent over the network by the host, and a native extension DLL on the client writes these values into the client's own game objects. The client engine renders the overwritten state.

**It is not lockstep, and not two sides simulating independently.**

### Who does what

| | Host | Client |
|---|---|---|
| Simulation authority | Sole authority | None — presentation only |
| NPC AI / orders | Vanilla AI runs and creates orders for real | Blocked / disabled; nothing executes locally |
| Ship position / orientation | Result of real simulation | Driven by the host's pose stream, written back every frame |
| Combat / damage / death | Resolved and adjudicated by the host | Follows the host's result |
| Order display | Real orders | Mirror of the host's orders (display only) |
| Visuals / physics / effects / UI | Normal | Normal |

### How ships move (pose stream)

- At scenario start the host sends an initial snapshot (INIT SNAP) with position/orientation of every mapped ship.
- After that the host samples each ship's pose at about 20 Hz and sends batched packets (up to 8 ships / 768 bytes per packet) over an unreliable channel; it adapts to 20 / 12.5 / 8 / 5 Hz depending on RTT / packet loss.
- The client interpolates / buffers the stream and writes the objects back into the engine state every frame through native positioning calls; across zones a 3D offset prediction + zone compensation avoids jumps.
- Writing the pose back is mandatory: the client engine still runs physics / default orders that move ships, and skipping the write-back causes drift followed by teleporting. A ship may skip the write only while it stays within 2 m of the pose (for at most 1 second); any drift is written back immediately.

### Where my orders go on the client (intent uplink)

1. Orders given on the client (right-click / panels) **never execute locally**. Lua relay and a queue watcher capture them and build an "intent" packet (order type + target + coordinates and full parameters) that is sent to the host.
2. The host resolves them to its own objects and creates/executes the real orders with the vanilla engine (`CreateOrder` / `x4mp_host_ui_order`); bulk commands are replayed across frames (limit: at most 4 orders per 8 ms).
3. The host mirrors order state (current order, target, position, assignment, ...) back to the client as change rows.
4. Cancellations travel the same way (`CancelAll`): the host really cancels.

### How the client is turned into a "puppet"

1. **Block orders**: on the client, `CreateOrderInternal` rejects order creation from AI / external / mission scripts (only UI display purposes, the Lua export path and this DLL's own `order_wait` cleanup are let through).
2. **Follow the pose**: host poses are interpolated/buffered and written back every frame (native `SetObjectSectorPos` etc.); the client makes no local decisions.
3. **Display only**: when the vanilla client UI reads order / assignment / position data, DLL hooks (e.g. `GetComponentData`) answer straight from the host mirror table; the few display orders created by Lua are controlled (disabled / cleaned up / reused) — displayed, never executed.

### Other synchronized systems

- Ship / station hull, shield and damage events; fire, hit, docking and similar events.
- **Teleport takeover**: the native layer detects a hero UID change and notifies the peer; host and client are mutually exclusive; the old flagship stays as an untaken-over NPC (`X4MP NPC N [SYNC]`); conflicts roll back automatically.
- **Ghost hero**: each side keeps an `X4MP Ghost` replica of the peer's hero (position / orientation / equipment display).
- Trade, station and other sync channels.

### Network & performance

- 196 ships in steady state use about 2–2.6 Mbps; a virtual LAN should provide ≥ 5 Mbps, ~400 pps and a median RTT < 100 ms.
- Low FPS is usually not bandwidth but CPU / logging / order storms; r65 / r66 added log caps, target-less order cleanup, a per-frame budget for host UI intents, a stale-write budget and the r65 flicker fix.

### Known limitations (0.2.6)

- **Station damage / destruction is not in sync yet (known bug, unfixed)**: the host's stations lose hull / explode faster than the client's; after the host's station is destroyed the client's station still exists; attacking ships stop because their target is gone. Planned as the first fix in 0.2.7.
- **Fleet assignment / fleet hierarchy UI is not available** in this version.
- On the client's hardware baseline, a 196-ship battle runs at about 25–35 FPS, not 60.
- The client's view lags slightly behind the host (the cost of interpolation buffering).
- The explored-fog area on the client's map may be slightly larger than the host's: display only — it does not affect ships, orders or combat consistency.

### Glossary

| Plain words | Term in docs / source |
|---|---|
| Ship position and orientation | pose (位姿) |
| A command given to a ship | order (订单) |
| A copy of host data for the UI to read | mirror (镜像) |
| Intercept at a function entry | hook (钩子) |
| Native extension inside the game process | DLL (`x4mp_native.dll`) |
| Replica of the peer's hero on a client | X4MP Ghost |

## Package layout (for people who want to dig in)

```text
X4MP-0.2.6/
  extensions/       copy into <X4 game dir>/extensions/
    x4mp_native/    core native DLL + UI Lua (x4mp_bridge / x4mp_order_relay / x4mp_order_mirror)
    x4native/       underlying native extension framework
    x4mp_test/      test-world scripts
    x4mp_campaigns/ campaign scenario (Break the Monopoly)
  source/           DLL source x4mp_native.cpp + build.bat
  tools/            connection scripts (小蓝盾 / Porthole one-click scripts), double-instance test, campaign editor
  docs/             documents (0.2.6 summary, known bug, experiment designs, ...)
```

## What's new in 0.2.6 (r66)

- r60–r62: client turned into a pure puppet; batched pose packets (8 ships / packet) + adaptive rate; cross-zone compensation on by default; order mirroring is display-only.
- r66: performance optimizations and a fix for the client "flicker/teleport" introduced in r65 (restored per-frame pose correction; only a ≤ 2 m deviation may skip the write).
- Runtime behavior: r62 runtime + r65 / r66 performance work; fleet features (r63 / r64) are not included.

## Legacy

- The 0.1.1 installer scripts, docs and files are archived under [`legacy/v0.1.1/`](legacy/v0.1.1/) (historical, no longer maintained).

## Contact & bug reports

- Email: **Gliese720@outlook.com**
- To report a bug, please send your log file to the email above:
  ```text
  C:\Users\<YourUserName>\Documents\Egosoft\X4\<SteamID>\x4native\x4mp_native\x4mp_native.log
  ```
  `<SteamID>` is the numeric folder under `Documents\Egosoft\X4\` (your X4 player/profile ID, e.g. `470743685`).
  Please send the log from the machine where the problem happened (the client log is especially useful; both sides' logs are best when host and client disagree), and mention which side you were (host / client) and roughly when it happened.

## Credits & License

- **eg3r**: the X4Native framework; Porthole tunnel integration (connect without port forwarding).
- **Egosoft**: X4: Foundations and its modding interface.
- Everyone who tested.
- Original parts (the `x4mp_*` extensions and `tools/`) are released under the MIT licence (see [`LICENSE`](LICENSE)); `x4native` is eg3r's framework and remains his. X4: Foundations and all game assets belong to Egosoft. Non-commercial fan project — please do not sell it.
