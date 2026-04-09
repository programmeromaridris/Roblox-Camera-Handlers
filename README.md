# Roblox Camera Handlers

A collection of three independent camera scripts for Roblox covering different game perspectives and feel. Each script is self-contained and can be dropped into a project without modifying the others.

---

## Cameras at a Glance

| Camera | Perspective | Key Features |
|---|---|---|
| **First-Person** | FPS / locked first-person | Head bob, turn lean, velocity FOV, mouse lock, mobile support |
| **Isometric** | Top-down isometric | Fixed angle, scrollwheel zoom, smooth lerp |
| **Third-Person Effects** | Third-person addon | Camera sway, walk bobble, damage shake with blur |

---

## First-Person Camera

A fully scriptable first-person camera that replaces Roblox's default camera entirely. The script lives in `StarterCharacterScripts` and runs as a `LocalScript`.

### Features

- **Mouse-locked rotation** — cursor is hidden and locked to center; toggle cursor visibility with **F**
- **Head bobbing** — sine-wave vertical oscillation that speeds up significantly while walking
- **Turn lean (Z-tilt)** — the camera rolls slightly in the direction of horizontal mouse movement and returns to 0 smoothly
- **Velocity-driven FOV** — field of view expands as the player accelerates, then lerps back at rest
- **Character transparency** — all `BasePart` descendants are set to fully transparent on start so the camera isn't occluded by the player's own head
- **Character steering** — the character's yaw is synced to the camera's Y angle every frame so the body faces where the player looks
- **Mobile support** — `TouchMoved` feeds the same `UpdateCameraRotation` path as mouse input
- **Window refocus** — mouse is re-locked automatically when the player clicks back into the game window

### Config

| Variable | Default | Description |
|---|---|---|
| `sensitivity` | 0.4 | Mouse/touch rotation multiplier |
| `camSmooth` | 16 | Lerp speed for camera position |
| `camOffset` | 2 | Camera height above character feet (studs) |
| `defaultFOV` | 60 | Resting field of view |
| `fovChange` | 8 | Maximum extra FOV added at top speed |
| `maxFOVvelocity` | 10 | Velocity at which FOV is fully expanded |
| `fovSmooth` | 3 | FOV lerp speed |
| `bobSpeed` | 0.2 | Base idle bob frequency |
| `bobDistance` | 0.2 | Vertical bob amplitude (studs) |
| `bobWalkMulti` | 55 | Multiplier applied to `bobSpeed` while walking |
| `walkVThreshold` | 9 | Velocity to switch from idle to walk bob |
| `turnLeanAmt` | 320 | Divisor for tilt-per-mouse-delta calculation |
| `turnLeanSmoothing` | 0.9 | Seconds for Z-tilt to return to 0 |
| `turnLeanMax` | 0.2 | Maximum Z-tilt in radians |
| `maxVerticalAngle` | 80° | Vertical look clamp |
| `unlockMouseButton` | F | Key to toggle cursor visibility |

### How It Works

Every `RenderStepped` frame:
1. `UpdateCameraPosition` calculates the target world position using the character's root part plus a sine-wave head bob offset.
2. `SmoothCameraZAxis` decays the Z-tilt back toward 0 at a constant rate per second.
3. `UpdateFOV` lerps the camera's `FieldOfView` toward a target derived from the character's current velocity.
4. The camera `CFrame` lerps toward `targetCFrame` at `camSmooth` speed.
5. The character is pivoted to match the camera's yaw so the body follows the look direction.

Mouse input feeds `UpdateCameraRotation`, which accumulates horizontal and vertical angles into `targetRot` and calculates the Z-tilt from the horizontal delta.

---

## Isometric Camera

A simple fixed-angle isometric camera that follows the player's head and supports scrollwheel zoom. Designed for top-down or strategy-style views.

### Features

- **Fixed isometric angle** — camera points at the player's head from a constant diagonal direction
- **Scrollwheel zoom** — scroll up to zoom in, scroll down to zoom out, clamped between min and max distances
- **Zero rotation input** — the player cannot orbit or tilt the camera

### Config

| Variable | Default | Description |
|---|---|---|
| `MIN_ZOOM` | 12.5 | Closest the camera can get (studs) |
| `MAX_ZOOM` | 50 | Furthest the camera can get (studs) |
| `ZOOM_SPEED` | 2 | Studs changed per scroll tick |
| `baseOffsetDir` | `(1, 1.2, 1).Unit` | Direction of the isometric offset from the character |
| `currentZoom` | 25 | Starting zoom distance |

### How It Works

Every `RenderStepped` frame, the camera position is recalculated as `head.Position + (baseOffsetDir * currentZoom)` and `CFrame.lookAt` points it back at the head. No lerping — the camera snaps directly, which is appropriate for a locked isometric perspective.

To change the isometric angle, modify `baseOffsetDir`. For example:
- `Vector3.new(0, 1, 1).Unit` — side-on isometric
- `Vector3.new(1, 2, 1).Unit` — steeper top-down feel

---

## Third-Person Camera Effects

An addon for Roblox's default third-person camera that layers additional effects on top without taking full control. Does **not** set `CameraType = Scriptable` — it runs alongside the default camera. Placed in `StarterCharacterScripts`.

### Features

- **Camera sway** — the camera rolls subtly in the direction of mouse movement, smoothed with a lerp
- **Walk bobble** — `CameraOffset` oscillates on a sine/cosine wave while the player moves above minimum speed, decays to zero at rest
- **Damage shake** — on taking 20+ damage, a Perlin noise-based shake fires with decreasing trauma over time; optionally adds a `BlurEffect` to `Lighting` for the duration
- **Velocity FOV** — FOV lerps between `minFOV` and `maxFOV` based on a time-accumulated run ramp rather than raw velocity, giving a smoother build-up/decay feel

### Config

| Variable | Default | Description |
|---|---|---|
| `minFOV` | 70 | FOV at rest or walking speed |
| `maxFOV` | 90 | FOV at full sprint |
| `minSpeed` | 16 | Minimum `WalkSpeed` for bobble to activate |
| `maxSpeed` | 20 | `WalkSpeed` considered "sprinting" for FOV |
| `timeToMax` | 0.5s | Time to fully ramp up to max FOV |
| `fallOffSpeed` | 1.6 | How fast trauma decays per second |

### Camera Shake API

```lua
shakeCamera(initialTrauma, shakeCentre, blur)
```

| Parameter | Type | Description |
|---|---|---|
| `initialTrauma` | number (0–1) | Shake intensity. Shake magnitude is `trauma²`, so 0.5 = 25% max shake |
| `shakeCentre` | Vector3 or nil | If provided, shake is attenuated by distance from this point |
| `blur` | boolean | If `true`, adds a `BlurEffect` to `Lighting` scaled by current shake magnitude |

The shake loop runs on `Heartbeat` and decrements `trauma` by `fallOffSpeed` per second until it reaches 0, at which point `CameraOffset` is reset to zero and the blur effect is destroyed.

The `HealthChanged` listener fires `shakeCamera(1, nil, true)` automatically when the player takes 20 or more damage in a single hit.

---

## Known Limitations & TODOs

**First-Person:**
- Character transparency is set once on script start and is not restored if the character respawns — the script should reconnect on `CharacterAdded`
- The F key toggle sets `MouseBehavior` to `LockCenter` in both branches, so the cursor is never actually freed — the `true` branch should use `Enum.MouseBehavior.Default`
- Bob speed switches abruptly between idle and walk frequencies with no interpolation, which can cause a visible jump in camera position at the threshold

**Third-Person Effects:**
- `shakeCamera` calls `RunService.Heartbeat:Wait()` twice per iteration (once for the loop yield, once for the `fallOffSpeed` decrement) — the second call's delta time is discarded, making decay slightly inconsistent
- `character` and `humanoid` are resolved inside every `RenderStepped` callback via `CharacterAdded:Wait()` — this is unnecessary overhead that should be cached at the top level and refreshed on respawn
- Camera sway is applied as a raw `CFrame.Angles` multiplication on top of the default camera each frame, which can drift if the game runs at variable framerates — it should be delta-time scaled

---

## License

MIT — use freely in your own Roblox projects.
