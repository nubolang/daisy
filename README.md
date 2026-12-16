# Daisy 0.1

A reusable, backend-independent 2D game engine for Nubo. Terminal games are one possible use: Daisy does not require a map, walls, a player, entities, collision rules, or a particular rendering style. The CLI backend uses Nubo's native terminal session. No shell launcher, background keyboard reader, or external game-engine package is required.

## Quick start

Use a Nubo build exposing `@std/terminal.TerminalSession`, `@std/time.monotonicNs`, `@std/time.sleepUntil`, and `@std/io.StringBuilder`. Run the standalone, map-free example:

```sh
nubo daisy/examples/minimal.nubo --loglevel error
```

A game owns its scene and selects its adapters:

```nubo
import daisy from "./daisy/daisy"
import cli from "./daisy/render/cli/cli"

let renderer = cli.Renderer(48, 19)
let keyboard = cli.Keyboard(["up", "down", "left", "right"], interruptKey: "quit", escapeQuits: true)
keyboard.bind("up", "move-up")
keyboard.bind("q", "quit")
let engine = daisy.Engine(renderer, keyboard, tickRate: 20, fps: 30,
    quitKey: "quit", ready: fn(output: any) bool { return output.fits() })
engine.run(MyScene())
```

`MyScene` is an application-defined struct, not a special engine class. See `examples/minimal.nubo` for a complete working-shaped example, including all scene methods.

## Engine and scene contract

| Member | Purpose |
| --- | --- |
| `running: bool` | Set false to leave the loop. The engine also supports an optional quit action. |
| `start(canvas: any) void` | Initialize a fresh backend-created canvas. |
| `onKey(key: string) void` | Consume a normalized key or application action. |
| `update(dt: float) void` | Advance simulation by a fixed delta in seconds. |
| `draw(canvas: any) void` | Compose the frame; retained drawing is supported. |

`Engine(renderer, input, tickRate=12, fps=30, inputRate=120, maxCatchUp=3, maxInput=16, quitKey="", ready=nil)`:

- Independent simulation, input, and presentation rates. Fixed simulation steps use the monotonic clock, preserve fractional time, and cap catch-up work. The loop sleeps to monotonic deadlines instead of spinning.
- The input batch is bounded, so key floods cannot starve simulation. No implicit game action, movement speed, border, map, or default quit binding is imposed by the core.
- `quitKey` is dispatched to the scene first (allowing a save), then stops the loop. Set it to the same action emitted on Ctrl+C. `ready(renderer)` is optional; when false, simulation and ordinary actions are paused, the quit action remains available, and presentation continues. This is useful for small-terminal handling.
- `frames`, `ticks`, `droppedTicks`, `measuredFps`, and `measuredTps` expose scheduling counters and recent rates. They are not hardware performance guarantees.
- `prepare(scene)`, `dispatch(scene,key)`, `advance(scene,elapsedNs)`, and `render(scene)` support deterministic stepping. For manual rendering, open the chosen renderer first; `prepare` initializes a fresh canvas. The headless renderer can be used for tests without a real terminal.
- The engine registers adapter cleanup before opening/starting them. On ordinary exit or runtime error that unwinds defers, the terminal session is closed. Forced process termination cannot guarantee cleanup.

### Adapter contract

A renderer implements `createCanvas() any`, `open()`, `present(canvas)`, and `close()`. The core does not require even `canvas.clear()`; a canvas's drawing contract is chosen by the renderer and scene. An input adapter implements `start(renderer)`, `next() string`, and `stop()`. The renderer argument is the opened adapter, allowing the CLI input to share its native session without the engine knowing about terminals. Independent inputs may ignore the argument. `next()` must be nonblocking; an empty string means no action is available. Both stop and close must tolerate partially initialized adapters.

## Native CLI backend

Import `daisy/render/cli/cli`.

- `Renderer(width,height,alternateScreen=true,hideCursor=true,centered=true)`: fixed logical canvas, automatically centered when the physical terminal is larger. On resize, row caches are invalidated and the screen is redrawn. A terminal smaller than `width+1` by `height` shows a resize message; the extra column prevents wrapping. Use the engine's optional `ready` callback to pause gameplay while too small.
- `Keyboard(repeatKeys=[],repeatInterval=85,repeatDelay=140,interruptKey="escape",escapeQuits=false)`: timing arguments are milliseconds. Native key events provide press/release filtering and controlled repeats only for listed keys. Configure repeat keys using lowercase physical names (arrows, letters, or a literal space). `bind(key,action)` maps exact normalized keys, so uppercase letters can retain a distinct meaning. Unmapped keys remain available to the scene. Named arrows remain `up`, `down`, `left`, `right`; printable text retains case; Space is `" "`. Escape can be mapped to the interrupt action. `heldKeys` indicates negotiated support; `isDown(key)` is available on supporting terminals. Older terminals fall back to ordinary terminal key repeats; without release metadata, exact hold detection and distinguishing repeated press events are impossible.
- The renderer creates one `TerminalSession`; keyboard startup enables raw mode and negotiates held-key support on that same session. Ctrl+C is translated into the configured interrupt action. The session owns restoration of raw mode, cursor visibility, alternate screen, and negotiated keyboard modes.
- `Surface(width,height)` creates a detached ASCII canvas. `Renderer.encode(surface)` can be used without opening a terminal for tests and benchmarks. It emits only changed rows, in one batch via a reusable string builder. `writes` and `rowsWritten` count output operations.
- `setPalette(dict)` registers game-owned ANSI SGR prefixes. Existing named colors are supported (`red`, `green`, `yellow`, `cyan`, `white`, `gray`, `darkgray`, `blue`, `magenta`). `NO_COLOR=1` disables styles. Palette entries are trusted game code; do not insert untrusted terminal control sequences into a canvas.

## Retained cell canvas

`daisy/render/cells/surface` is optional and shared by the CLI and headless backends. It uses zero-based logical coordinates and single-column ASCII cells, clipping writes to the canvas. Unicode width, graphical pixels, sound and continuous collision detection are not implemented.

| Method | Description |
| --- | --- |
| `text(x,y,value,tone="white")` | Clipped horizontal text. |
| `put(x,y,glyph,tone="default")` | One ASCII cell. |
| `fillRect(x,y,width,height,tone="white",glyph="#")` | Filled rectangle with a configurable glyph. |
| `rect(x,y,width,height,tone="white",glyph="#")` | Outline with a configurable glyph. |
| `box(x,y,width,height,tone="white",horizontal="-",vertical="|",corner="+")` | Optional framed UI; all characters are configurable. |
| `sprite(x,y,lines,tone="white")` | Opaque ASCII sprite rows. |
| `clear()`, `clearRow(y)`, `plain()` | Clear or snapshot the retained surface. |

## Geometry, entities and game-owned movement

Import `daisy/daisy`. These tools are optional and have no terminal or world dependency.

- `Vector2(x=0.0,y=0.0)`: add, scale, dot product.
- `Rect(x,y,width,height)`: AABB overlap and point containment.
- `Camera2D(x=0.0,y=0.0,zoom=1.0)`: continuous world/screen transforms.
- `Entity(x,y,width=1.0,height=1.0)`: continuous position, velocity, bounds, active state and integration. Collision response is always game-defined.
- `Timer(seconds)`: simulation-time countdown, `update(dt)`, `ready()`, `reset()`.
- `Move(target,dx,dy)`: one-shot proposal for objects with `x`, `y`, and `setPosition(x,y)`. The game may reject, redirect or commit it. Stale/rejected proposals cannot move their target.

```nubo
let actor = daisy.Entity(4.0, 5.0)
let proposal = actor.prepareMove(1.0, 0.0)
if proposal.toX > 4.0 {
    proposal.reject("Custom game rule")
}
if proposal.commit() {
    actor = proposal.target
}
```

Both `Entity` and `grid.Actor` support `prepareMove` and `tryMove(dx,dy,rule)`. Explicit proposal reassignment is useful on runtimes with value-copy behavior. No automatic collision or map lookup happens in `prepareMove`.

## Optional grid toolkit

Import `daisy/grid/grid` only when needed.

- `TileMap(width,height,generator=nil,border="",solidGlyphs="",outside=" ",outsideSolid=true)`: finite lazy cached ASCII rows. The default map has **no visible border**, no solid interior glyphs, and writable edge cells. A generator implements `row(y,width) string`. An explicit `border` reserves edge cells; choose `solidGlyphs` independently. `contains`, `row`, `get`, `set`, `setText`, and `solid` are available. Outside glyph and outside collision are separate options. A game can ignore `solid()` and implement any movement rule.
- `ChunkMap(width,height,generator)`: sparse, unbounded world with negative coordinates. The generator provides `generate(cx,cy,width,height)` returning rows. Supports `get`, `set`, `span`, `restore` and a revision counter. The game owns generation, persistence and chunk eviction policy (the current cache does not evict automatically).
- `Camera(width,height,marginX=0,marginY=0)`: grid viewport with dead zone, bounded `follow` and unbounded `followFree`; `contains` and `put` helpers.
- `Actor(x,y,glyph="@",tone="white",solid=false)`: optional grid actor. `move(dx,dy,map=nil)` is a convenience; `prepareMove` permits arbitrary game rules.
- `GridIndex(width,height)`: row-bucket occupancy index. The game maintains it on movement/spawn/despawn.

## Headless backend and checks

Import `daisy/render/headless/headless`. `Renderer(width,height)` stores the latest plain frame and presentation count. `Surface(width,height)` creates a detached surface. `ScriptedInput(keys,fallback="q")` returns scripted actions; it is not a real-time clock. Use explicit `advance` calls for deterministic simulation tests.

```sh
nubo daisy/tests/core.nubo --loglevel error
nubo daisy/tests/native-input.nubo --loglevel error
nubo daisy/examples/minimal.nubo --loglevel error
```

The tests exercise optional boundaries, custom drawing and palettes, resize cache invalidation, fixed-step catch-up, action dispatch, and the native-input adapter against a fake session. They still need to be executed with a compatible Nubo runtime. The supplied native terminal API example is the basis of the migration; no installed Nubo interpreter was available in the authoring environment. Real terminal negotiation, cleanup, callback semantics, gameplay, and performance require local verification.

## Migrating from Daisy 0.3

- Replace `./play.sh` with `nubo main.nubo --loglevel error`.
- Replace `cli.Keyboard(interval,stopKey)` with named repeat and interrupt configuration. `Input.start` now receives the opened renderer. `next()` must no longer block.
- For old bordered finite maps, explicitly supply `border`, `solidGlyphs`, and (if required) `outside` to preserve the previous semantics.
- Use `quitKey` and matching `interruptKey` for reliable graceful exit. Use `ready(renderer)` to pause while the physical terminal is too small.
- The scene lifecycle, geometry API, chunk map, movement proposals, retained drawing, and game-defined layers remain available. Daisy is source-distributed: both bundled games contain the same library directory.
