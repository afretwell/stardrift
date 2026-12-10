# STARDRIFT → Bevy: Roadmap to Star Citizen–class systems

This document lays out what it would take to rebuild STARDRIFT (`prototype/stardrift.html`, a single-file WebGL2 prototype) in **Rust + Bevy**, aiming for a close 1:1 match with the *systems* of Star Citizen (SC). It is ordered so that each phase ends with something you can play, and the decisions that are hard to undo come first.

> **The honest framing.** Matching SC's *systems* is a tractable engineering problem for a small, senior team. Matching SC's *content volume* (hundreds of hand-built ships, cities and characters) is a headcount problem no engine solves. Matching SC's *visual fidelity* takes a modern GPU renderer, and Bevy is still catching up there. This roadmap targets systems parity first, then a fidelity budget, and treats content as a production pipeline to scale rather than an engine feature.

---

## 0. Ground rules (decide these before writing gameplay code)

| Decision | Choice | Why it's hard to change later |
|---|---|---|
| World coordinates | **`big_space`**: integer grid cells plus f32 local transforms, with **nested grids** | Every transform, physics body, network message and save record depends on it. SC's 64-bit "zones" took years to add to CryEngine afterwards. |
| Physics | **Avian** (ECS-native, has an `f64` feature) as the default; evaluate **bevy_rapier** if you need several physics worlds | Ship interiors need one physics space per ship (see §3). Check the current multi-world support of both before committing. |
| Network model | **Server-authoritative**, client prediction for your own ship/body only, interpolation for everything else | SC's netcode debt comes from retrofitting authority. Pick it from the first day. |
| Server/client split | One Cargo workspace; `sim` crate is headless and shared; `client` adds rendering/audio/UI | A headless server is `MinimalPlugins` + `sim`. If gameplay logic ends up in render systems, you can't extract it later. |
| Entity identity | Globally unique, stable IDs (UUIDv7 or a 64-bit snowflake) on every persistable entity, separate from Bevy's `Entity` | Persistence, replication and server handoff all key off it. Bevy `Entity` IDs are process-local. |
| Bevy version | Pin one release; budget a migration every ~3–4 months | Bevy still makes breaking changes every release. Plan for that; don't fight it. |

**Workspace layout**

```
stardrift/
  crates/
    sd_math        # big_space glue, frames, orbital math (no Bevy render deps)
    sd_sim         # all gameplay systems: flight, components, damage, economy (headless)
    sd_net         # protocol, replication components, prediction (lightyear or replicon)
    sd_world       # procedural planets, POI placement, streaming (CPU side)
    sd_render      # terrain/atmo/cloud shaders, post, materials
    sd_ui          # HUD, MFDs, mobiGlas-equivalent, terminals
    sd_persist     # entity graph store client, serialization schemas
  apps/
    client/        # full game
    dgs/           # dedicated game server (headless)
    replication/   # replication/state service (see §9)
    tools/         # planet editor, ship editor, data validators
```

---

## 1. STARDRIFT → Bevy system map

What the prototype already shows, and what each part becomes.

| STARDRIFT (JS) | Prototype technique | Bevy target | SC equivalent |
|---|---|---|---|
| `rebaseFloatingOrigin` | Shift the whole world when the ship passes 8 km | `big_space` grids (no rebasing; camera-relative rendering is automatic) | 64-bit zones |
| `collectPlanetPatches` / `buildTerrainPatch` | Cube-sphere quadtree, 16×16 patches, skirts, LRU cache of 180 | Same algorithm with async meshing on `AsyncComputeTaskPool`, later GPU compute | Planet Tech v4/v5 |
| `stepPhysics` flight branch | Velocity integration, coupled damping, speed clamp | Force/torque per thruster on an Avian rigid body, plus a flight-control system (§4) | IFCS |
| `s.power`, `subsystems`, `shields[4]` | Three-way power triangle, 4 shield faces | Component entities plus a resource network (§5) | Engineering / resource network |
| `qtSpool` / `qtActive` | Spool up, align, lerp to beacon | Quantum state machine with obstruction checks and fuel (§4.4) | Quantum travel |
| `INTERIOR` / `EVA` modes | Separate camera modes; interior is drawn in a separate local pass | A real walkable interior in a nested ship grid (§3) | Physicalized grids |
| `stepMiningLaser` | Heat window 38–88 %, fracture above 96 % | Rock entities with a mass/resistance/instability model plus fracture into fragments | Mining 2.0 |
| `renderTerminal` | Static price table | Simulated economy with supply and demand per station (§7) | Quantum economy sim |
| `SFX` (WebAudio HRTF) | Procedural synthesis | A Bevy audio middleware crate with HRTF, occlusion, and a "space vs atmosphere" mix | SC audio / Wwise |
| Bloom + ACES + log depth | Multi-pass WebGL2 | Bevy HDR camera, bloom, tonemapping, reverse-Z (Bevy's default) | Gen12 renderer |

---

## 2. Phase 1: Single-player core loop (≈ 3–4 months, 1–2 engineers)

Goal: STARDRIFT parity in Bevy, but on the right foundations.

1. **Large world**
   - Add `big_space`. The root grid is the star system; each planet and moon gets a child grid that rotates with it, so landing pads stay put on a spinning planet.
   - The camera is a `FloatingOrigin` entity. Remove all manual rebasing.
   - Orbital mechanics: use rails (Keplerian, deterministic from time) for planets and moons. Don't simulate N-body; SC doesn't either.
2. **Flight model v1**
   - Ship = Avian `RigidBody::Dynamic` with mass and inertia tensor taken from the collider.
   - `Thruster` entities (main, retro, maneuvering) each have a position, direction and max force. A thruster *allocation* step turns the desired linear and angular acceleration into per-thruster throttles. That's what makes ships feel different.
   - Flight control (IFCS-like): coupled mode works out the thrust needed to reach the commanded velocity; decoupled mode passes inputs straight through. Speed limits come from the flight mode (SCM/NAV-like modes), not a hard clamp.
   - Input: `leafwing-input-manager` (keyboard/mouse, HOTAS, gamepad).
3. **Procedural planets v1**
   - Port the quadtree. Mesh patches off the main thread (`AsyncComputeTaskPool`), upload when ready, and keep "children ready before parent hides" (the prototype already does this correctly).
   - Use a deterministic, seeded height function (FastNoise2 bindings or a Rust noise crate), shared by the renderer *and* the physics/collision code so they agree.
   - Physics colliders only for patches within ~2 km of any physics body; use heightfield or trimesh colliders generated with the patch.
4. **Rendering baseline**
   - HDR camera, bloom, tonemapping, TAA or SMAA, cascaded shadow maps.
   - Atmosphere: start from Bevy's built-in procedural `Atmosphere`. For ground-to-orbit transitions you will likely need a custom precomputed-scattering pass (Bruneton or Hillaire) that works from outside the shell.
   - Skybox and starfield from a cubemap baked at build time.
5. **Combat v1**
   - Ballistic and energy projectiles as ECS entities, with **swept** collision (shape casts) so fast bolts can't tunnel through targets.
   - Lead-indicator and lock-on systems (the prototype's `solveLead` ports directly).
   - GPU particles via `bevy_hanabi`.
6. **UI**
   - HUD and MFDs rendered to texture so they can sit on cockpit screens (diegetic). `bevy_egui` for debug and tools only.

**Exit criteria:** fly from a station to a planet surface and back with no loading screens, no jitter at 1,000 km from the origin, and stable 120 fps on a mid-range GPU.

---

## 3. Phase 2: Physicalized grids (≈ 3 months, *the hardest technical system*)

This is what makes SC feel like SC: you walk around inside a moving ship, which sits inside a hangar on a carrier that is orbiting a planet.

1. **Nested reference frames.** Every ship with an interior owns a child `big_space` grid. Entities inside it have transforms *relative to the ship*.
2. **Local physics zones.** The interior simulates in ship-local space with *no* ship velocity, so players don't get flung around. Options:
   - several physics worlds (one per interior zone), if the physics crate supports it; or
   - a single world with "zone" collision layers, applying the ship's acceleration as a fictitious force to interior bodies (cheaper, slightly less correct).
3. **Zone transitions.** When a body crosses a zone boundary (airlock, cargo ramp, hangar door), re-parent it to the new grid and convert position, velocity and angular velocity between frames *in the same tick*. This conversion is the main source of bugs. Write property tests for it.
4. **Nested zones.** A ship landed in a carrier hangar re-parents to the carrier's grid. Recursion depth of 3–4 covers every SC case (planet → station → hangar → ship → vehicle).
5. **Character controller.** A kinematic capsule with gravity taken from the *current zone* (artificial gravity in ships, planetary gravity outside, zero-g during EVA). Zero-g movement uses thrust plus magboots on surfaces.
6. **Doors, elevators, ladders, seats** as interaction entities with an "operator" state. Seats hand control from the character controller to ship flight control.

**Exit criteria:** walk through a ship that is flying a loop, exit through the airlock into EVA, push off the hull and re-enter, with no jitter and no fall-through. Then land the ship in a moving carrier and walk out.

---

## 4. Phase 3: Ship systems depth

### 4.1 Component and item model
- Every ship is a *tree of item ports*: hull → power plant, coolers, shield generators, quantum drive, weapons, missile racks, fuel tanks, cargo grid.
- Items are entities with a stable ID, class data (from data files) and state (health, wear, temperature, charge).
- Data-driven: ship and item definitions in RON or TOML, hot-reloaded. Designers balance without recompiling.

### 4.2 Resource network (Engineering)
- A directed graph: power, coolant, fuel and ammo flow from producers to consumers.
- Solve it every N ticks (not every frame): allocation by priority, heat build-up, overheating, fuses, misfires.
- Player-facing: power triangle (prototype), per-component toggles, and physical repair (the prototype's interior multi-tool becomes component replacement and fuse swaps).

### 4.3 Damage model
- **v1:** health per item port, with damage passed from hull zones to the components inside them (better than the prototype's random subsystem hit).
- **v2:** armor penetration (projectile velocity, mass and angle against armor thickness), internal ray continuation, crew damage.
- **v3 (Maelstrom-like):** detachable parts. Pre-authored fracture pieces per ship section, swapped in at runtime. Don't attempt real-time Voronoi on hull meshes.

### 4.4 Quantum travel
- Spool → calibrate (to the target) → jump → exit, with fuel consumption and drive-class speed and cooldown.
- **Obstruction check:** raycast the planned path against planet spheres and refuse the jump (or route around) if blocked. The prototype is missing this and will fly straight through planets.
- Interdiction: a "quantum dampener" field that forces an exit.
- Multi-system: jump points as authored tunnels (an instanced spline flight sequence), with a server handoff in the middle (§9).

### 4.5 Atmospheric flight
- Lift and drag per ship from a simple aero model (wing area, lift/drag coefficients by angle of attack). Heating and atmospheric-entry VFX are driven by dynamic pressure, not just speed.
- G-force accumulation on the pilot leading to greyout or blackout.

---

## 5. Phase 4: FPS layer

1. **Characters.** A skeletal rig with Bevy's `AnimationGraph` for locomotion blending. Add procedural IK (foot placement, hands on controls) yourself or with a crate; Bevy's IK story is still thin.
2. **First-person-with-full-body.** SC renders the real body in first person. Do the same: a camera socketed to the head bone, plus a weapon-pose layer.
3. **Weapons.** Hitscan for short-range energy weapons, projectiles for ballistics, with recoil patterns, attachments, magazines as items.
4. **Physical inventory.** Containers (backpack, armor pockets, ship lockers, cargo boxes) with volume limits. Items physically exist in the world when dropped (this feeds persistence, §8).
5. **Medical.** Per-limb injuries, a med-gun, med-beds that act as respawn anchors.
6. **AI.** Behavior trees or utility AI (`big-brain`-style crate or custom), with a navmesh per *zone* (you'll need navmeshes that move with ships; generate them in ship-local space). Use separate AI for ship combat and for FPS.

---

## 6. Phase 5: Professions

| Profession | Core simulation | Notes |
|---|---|---|
| Mining | Rock mass, resistance, instability; laser power window; fracture into fragments; extraction to a hopper | The prototype's heat window is the seed. Add a chargeable laser with throttle; at the moment holding LMB *always* fractures the rock. |
| Salvage | Hull "scraping" (a material layer on hull sections), then structural salvage (cutting detachable parts from §4.3 v3) | Depends on the damage model. |
| Cargo/trade | Physical cargo boxes in standard SCU sizes on a cargo grid, freight elevators to station inventory | Ties into the item model and persistence. |
| Refining | Timed jobs at stations, yield by method | Pure backend job queue. |
| Bounty/missions | A mission system with templates plus generators, reputation per faction, crimestat/law | Data-driven; server-side. |
| Exploration/scanning | Pings, signatures (EM/IR/CS), scan-to-identify | Signature values come from the resource network (§4.2): hot ships are loud. |

---

## 7. Phase 6: Economy and missions (server-side)

- **Economy sim:** each station has inventories and production/consumption rates. Prices come from stock level relative to target. NPC haulers (simulated, not rendered unless nearby) move goods along trade routes. Player trading moves the same stock.
- Run it as a **separate service** ticking every 1–10 s, not inside the game server frame loop.
- **Missions:** templates (deliver X, kill Y, mine Z) instantiated by generators that read economy state ("Station A is short on medical supplies" → delivery contracts). Reputation gates mission tiers.

---

## 8. Phase 7: Persistence (design in Phase 1, build here)

SC's Persistent Entity Streaming (PES) means that anything dropped anywhere stays there. Build the same thing deliberately:

1. **Entity graph store.** Every persistable entity is a row (or document) with ID, class, parent (location: zone, container, port), and state blob. Postgres to start (JSONB state, tree queries via `ltree` or parent pointers); move to FoundationDB or CockroachDB if write volume demands it.
2. **Write path.** Game servers emit change events (`moved`, `state_changed`, `destroyed`) to a log (NATS JetStream or Kafka). A writer service batches them into the store. Servers never block on the database.
3. **Read path.** When a zone streams in on a server, it loads that zone's subtree from the store (plus a cache).
4. **Cleanup.** Clutter caps per zone, decay timers, and "abandoned" sweeps, or the database grows without bound. SC learned this the hard way.
5. **Player-owned state** (hangars, ships, inventory, wallet) lives in the same graph, with strict transactional updates for money and trades.

---

## 9. Phase 8: Multiplayer and server meshing

### 9.1 Single server (start here)
- Use `lightyear` (prediction, interpolation, rollback, input delay, UDP/WebTransport/Steam transports) or `bevy_replicon` (simpler, server-authoritative replication).
- Interest management: replicate only entities within relevance range of each client, using `big_space` grid cells as the spatial index.
- The client predicts its own ship and character; the server reconciles. Everything else is interpolated.
- Target 30 Hz server tick, 64–128 players per server before meshing.

### 9.2 Replication layer (SC's key architectural change)
- Split **state** from **simulation**: a replication service holds the authoritative entity state in memory (backed by §8), and game servers (DGS) *simulate* the entities they have authority over.
- Clients connect to the replication layer (or a gateway on it) instead of a single DGS, so a DGS crash doesn't lose world state. A new DGS picks up the entities.

### 9.3 Static then dynamic meshing
- **Static:** assign zones (planet, station, region of space) to fixed DGS instances. Entities crossing a boundary transfer authority: the old DGS hands off, the replication layer records the new owner, the new DGS starts simulating. Combat across a boundary needs read-only "ghost" copies on both sides.
- **Dynamic:** split and merge authority regions based on load (players and entities per cell). That's a distributed-systems project in itself: consistent ownership, handoff under latency, and no duplication or loss during split and merge. Budget for it and test with chaos tests (kill DGS processes during handoff).
- Orchestrate with Kubernetes (Agones for game-server fleets); this matches your existing k8s/ArgoCD tooling.

### 9.4 Services around the game
- Auth/accounts, entitlements (ships owned), insurance/claim, friends/party, chat, voice (a WebRTC SFU such as LiveKit), matchmaking for arena modes.
- Delta patcher and launcher; anti-cheat comes from server authority, plus server-side sanity checks on movement and fire rate.

---

## 10. Phase 9: Fidelity

Bevy's renderer is capable but younger than Unreal or Star Engine. Plan where you'll extend it:

| Feature | Bevy status (verify against the release you pin) | Plan |
|---|---|---|
| PBR, CSM shadows, HDR, bloom, TAA | Built in | Use as is. |
| Volumetric fog/light | Built in (local volumes) | Fine for interiors and stations. |
| Planet atmosphere from space | Built-in atmosphere is ground-oriented | Custom precomputed scattering pass. |
| Volumetric clouds | Not built in | Custom raymarched cloud layer (Horizon/Nubis-style) in a render-graph node. One of the largest render tasks. |
| Virtual geometry (Nanite-like) | Experimental meshlets | Use for static station and city geometry once stable; otherwise use traditional LOD chains. |
| Global illumination | Experimental (Solari ray-traced lighting), irradiance volumes, light probes | Baked probes for stations and interiors; screen-space or ray-traced GI as an optional high setting. |
| Virtual texturing / texture streaming | Not built in | Needed for planet surfaces at SC scale. Custom feedback-driven streaming. |
| GPU-driven culling and indirect draws | Partially built in | Extend for planet props (millions of instances). |
| Upscaling (DLSS/FSR) | Community or partial support | Required for SC-level settings at 4K. |

**Planet surfaces at SC fidelity** need: GPU-generated terrain (compute shaders), biome masks, a GPU scatter system for rocks/vegetation/POIs (deterministic from seed, so server and client agree on collision-relevant props), and terrain material blending with many layers. Plan on 2–3 graphics engineers for a year to reach "Planet Tech v4" quality.

---

## 11. Phase 10: Content pipeline (where the budget actually goes)

- **Editor.** Bevy doesn't have a shipping editor. Plan for **Blender as the level and ship editor** (component data exported via Skein or glTF extras) plus **custom in-game tools** (planet editor, POI placer, mission editor) built with `bevy_egui`.
- **Modular ships.** Build ships from kitbash modules with a strict connector contract (port positions, sizes, interior grid alignment), so one artist can assemble a new hull in days instead of months. (The same idea as Asset Forge's connector contract.)
- **Procedural generation** for planets, asteroid fields, derelicts, cave interiors and outpost layouts (grammar-based from modules).
- **AI-assisted assets** for props and filler textures; keep hero ships and characters hand-made or human-cleaned.
- **Validation in CI:** every ship and item data file is loaded headless and checked (ports resolve, mass > 0, colliders valid, LODs present) on every PR.

---

## 12. Testing and operations

- **Determinism tests** for the flight model, quantum travel and the resource network (fixed inputs → identical results).
- **Frame-conversion property tests** for zone transitions (§3.3).
- **Headless bot clients** (the same `sd_sim` with a scripted input source) for load testing servers: 500+ bots flying, trading and fighting.
- **Chaos tests** for meshing handoffs.
- **Telemetry:** server tick time, entity counts per zone, replication bandwidth per client, persistence lag. Use Prometheus and Grafana.

---

## 13. Rough sizing

| Scope | Team | Time |
|---|---|---|
| Phases 1–2 (single-player, physicalized grids) | 2–3 engineers | ~6–9 months |
| Plus phases 3–6 (systems depth, FPS, professions, economy) | 5–8 engineers, 2–4 artists | +12–18 months |
| Plus phases 7–8 (persistence, server meshing) | +2–3 backend/distributed engineers | +12 months (overlaps) |
| Phase 9 fidelity near SC | +2–3 graphics engineers | +12–24 months |
| Content at SC volume (100+ ships, many planets, cities) | Dozens of artists and designers | Open-ended: the real cost of SC |

**Biggest risks**
1. Physicalized grids together with physics-world support in the chosen crate (prototype this in week one).
2. Bevy's breaking changes and missing editor (absorb with pinning, scheduled migrations and custom tools).
3. Dynamic server meshing correctness.
4. Renderer gaps (clouds, virtual texturing, GI) that only appear late, once content is in.

**What to prototype first (in order):** big_space plus a quadtree planet you can land on → a ship you can walk inside while it flies → two headless servers handing a ship back and forth. If those three work, everything else is "just" scope.
