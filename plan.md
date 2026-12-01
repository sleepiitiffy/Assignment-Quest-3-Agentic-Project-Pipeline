# Plan: [interactive gallery]

<!-- Everything above Steps is yours. Write it yourself, in your own words.
     The agent writes the Steps. You cut them down before anything is built. -->

## Project
An Interactive Gallery where visitors can explore a small 3D exhibition containing multiple shapes. The shapes are the main focus of the experience. I want the environment to feel calming and minimal, with a zen-like atmosphere. Visitors should be able to interact with the shapes rather than just look at them. For a design class.

## The question
[What this prototype tests. What would tell you it works.]

## The experience
A clean white gallery. Keep the scene a white room, like a box. The front wall is removed (dollhouse/cutaway view) so you can see inside. The shapes will be primary colours. Add textures to them if possible to the material (no literal image textures; vary the material finish instead, e.g. matte, glossy, slightly metallic). Add a very comforting lighting. Keep the normal arrow cursor and add a faint short delicate pastel flowy stabilized streak/path behind it as it moves. Under the scene there are + and - round glassy glossy buttons with a wash of pastel, minimalistic, clean and readable font that matches the overall scene, subtle shadow casted subtly under it. At the top-right of the scene there is a checkbox for rotation/animation.

## Input, transformation, output, fallback
- Input: mouse hover, left click, left-drag, right-drag, clicking + and - buttons, checkbox for rotation/animation, browser window resize.
- Transformation: hover over a shape to make it glow or become highlighted. Click a shape to select it and change its colour (random primary colour). Drag the cursor vertically to change the selected shape's size — dragging in radius of the center of the shape will make it smaller and out of it will make it bigger (distance from shape center on screen, relative mapping/no jump). Left-drag moves/relocates shapes. + adds a random shape (cube/sphere/cone), fixed small/med size, random primary colour, at a random spot that does not collide. - removes the selected shape; when nothing is selected show a small message like "Select a shape first." Shapes rotate/animate continuously slowly, pause during interaction; checkbox toggles animation on/off for all shapes, freeze in place. Collision during both scaling and moving: shapes must stay inside the room and not overlap each other. When scaling, shape cannot be bigger than the room; bounding box must fit entirely inside the room with a small gap. Room is rectangular and matches browser window aspect ratio; recalculated on every window resize and shapes re-clamped inside.
- Output: a 3D white room box (front wall removed) with one cube, one sphere, one cone to start (small/medium/large, scattered random spots, different every reload), primary colours, varied material finishes, warm soft directional comforting lighting with gentle shadows, hover glow, colour change on click, move/scale interactions, flowy pastel cursor streak, UI buttons/checkbox.
- Fallback: laptop only. Phone not supported for v1 (mouse-only features: hover, right mouse button, left/right drag).

## References
| File | Use it as | Take | Leave |
|---|---|---|---|
| references/style.jpg | style: heavy reference | clean white gallery | [what to ignore] |
| references/theme.jpg | theme | [what to take] | [what to ignore] |
| references/theme 2 (1).jpg | theme | [what to take] | [what to ignore] |
| references/vibe.jpg | vibe | [what to take] | [what to ignore] |
| references/material variations.jpg | materials | material variations (vary material finish: matte/glossy/slightly metallic) | literal image textures not used |
| references/cursor.jpg | cursor | [replaced by flowy pastel streak; pixel cursor not used] | pixelated cursor |
| references/interfeace style.jpg | interface style | round and glass glossy, kind of like apple, wash of pastel, clean readable font matches overall scene, minimalistic, light shadow casted subtly under it | [what to ignore] |

## Limits
- Change only index.html (current Three.js project file). [confirm if sketch.js or other files allowed]
- Not now: change the lighting control, switch between different exhibition arrangements, phone/touch support.

## How I will check it
- On my laptop: I should see a white rectangular room box with front wall removed, matching browser window aspect ratio. Three shapes (one cube, one sphere, one cone) in primary colours with different material finishes and different sizes (small/medium/large), scattered randomly and different on every reload. Warm soft directional comforting lighting with gentle shadows. Hover makes a shape glow/highlight. Left click selects and changes it to a random primary colour. Left-drag moves/relocates. Right-drag scales by distance from shape center on screen (toward center smaller, away bigger), relative/no jump. Shapes cannot overlap and cannot leave the room; scaling cannot make bounding box bigger than room (small gap). + adds random cube/sphere/cone, fixed small/med, random primary colour, random non-colliding spot. - removes selected shape, or shows "Select a shape first." if nothing selected. Shapes rotate slowly, pause during interaction; top-right checkbox toggles animation on/off, freeze in place. Normal arrow cursor with faint short delicate pastel flowy stabilized streak. Buttons below scene: round, glassy/glossy, pastel wash, minimalistic, clean readable font, subtle shadow.
- On my phone: laptop only / not supported for v1.

## Steps

> **Project note:** This is a Three.js project in `index.html` . use Three.js/browser APIs already in the repo. All tunable numbers go at the top of the `<script type="module">` block in `index.html`. Checks are laptop-only unless you decide otherwise.

### Step 1 — Set up tunable constants and the white room box
**What to build:** Add a clearly named constants block at the top of the script in `index.html`, then replace the grey background/grid with a white rectangular dollhouse room (floor, back wall, left wall, right wall, ceiling; front wall removed). Make room dimensions match the browser window aspect ratio.
**Which functions to use, from the skills:** No Three.js skill loaded; use `THREE.Scene`, `THREE.PlaneGeometry`/`THREE.MeshStandardMaterial`, `THREE.Color`, and existing renderer/camera setup.
**What I should see on my laptop:** A white room box with the front wall removed. Tunable constants at top of script, e.g. `ROOM_HEIGHT`, `ROOM_DEPTH_BASE`, `ROOM_WALL_COLOR`, `ROOM_WALL_THICKNESS`, `FLOOR_COLOR`.

### Step 2 — Add warm comforting lighting and gentle shadows
**What to build:** Replace the current neutral lights with warm soft directional lighting and gentle shadows. Enable renderer shadow map, configure light shadow settings, and set floor/walls to receive shadows.
**Which functions to use, from the skills:** No Three.js skill loaded; use `THREE.AmbientLight`, `THREE.DirectionalLight`, `renderer.shadowMap.enabled`, `light.castShadow`, `mesh.receiveShadow`, shadow map size/bias settings.
**What I should see on my laptop:** The room feels warmer and softer; shadows are gentle, not harsh. Tunable constants, e.g. `AMBIENT_COLOR`, `AMBIENT_INTENSITY`, `DIR_LIGHT_COLOR`, `DIR_LIGHT_INTENSITY`, `SHADOW_MAP_SIZE`, `SHADOW_BIAS`.

### Step 3 — Add collision helpers with a visible debug check
**What to build:** Add bounding-box helper functions for room boundaries and shape-vs-shape overlap, including a small gap. Add a temporary debug visualization (e.g. `THREE.Box3Helper`) or console logs so collision can be tested before wiring interactions.
**Which functions to use, from the skills:** No Three.js skill loaded; use `THREE.Box3`, `Box3.setFromObject()`, `intersectsBox()`, `THREE.Box3Helper`, `Math.min/max`.
**What I should see on my laptop:** I can see or log bounding boxes and confirm room/overlap checks work. Tunable constants, e.g. `ROOM_COLLISION_GAP`, `SHAPE_COLLISION_GAP`, `DEBUG_COLLISION`.

### Step 4 — Create the three starting shapes
**What to build:** Replace the three identical cubes with one cube, one sphere, one cone (small/medium/large), in primary colours with varied material finishes (matte/glossy/slightly metallic, no image textures). Keep them in the same target array used by raycasting/DragControls.
**Which functions to use, from the skills:** No Three.js skill loaded; use `THREE.BoxGeometry`, `THREE.SphereGeometry`, `THREE.ConeGeometry`, `THREE.MeshStandardMaterial` (`color`, `roughness`, `metalness`).
**What I should see on my laptop:** Three different shapes with different sizes, primary colours, and visible finish differences. Tunable constants, e.g. `SHAPE_SIZE_SMALL`, `SHAPE_SIZE_MEDIUM`, `SHAPE_SIZE_LARGE`, `PRIMARY_COLORS`, `MATERIAL_PRESETS`.

### Step 5 — Place starting shapes at random non-colliding spots
**What to build:** On every reload, scatter the three starting shapes at random spots inside the room so they do not overlap each other and stay inside room bounds. Use the collision helpers from Step 3.
**Which functions to use, from the skills:** No Three.js skill loaded; use `Math.random()`, `THREE.Box3`, collision helper functions, position/clamp logic.
**What I should see on my laptop:** Each refresh gives a different valid layout; no shape overlaps another or sits outside the room. Tunable constants, e.g. `SPAWN_ATTEMPTS`, `SPAWN_GAP`, `ROOM_COLLISION_GAP`.

### Step 6 — Update hover glow and click-to-select behaviour
**What to build:** Keep hover emissive glow for the new shapes and update click so it selects a shape and changes it to a random primary colour. Store the currently selected shape for later removal, while preserving existing drag/click conflict guards (`isMoveDragging`, `suppressNextClick`, `rightDragCube`).
**Which functions to use, from the skills:** No Three.js skill loaded; use existing `pick()`, `glow()`, raycaster pointer events, `material.color.set(...)`, `Math.random()`.
**What I should see on my laptop:** Hover glow works on all shapes. Clicking selects a shape and changes it to a random primary colour. Dragging does not accidentally trigger selection. Tunable constants, e.g. `HOVER_GLOW_COLOR`, `PRIMARY_COLORS`.

### Step 7 — Update left-drag move with collision
**What to build:** Keep left-drag move/relocate using DragControls, but enforce collision during move so a shape cannot overlap other shapes or leave the room. Preserve existing DragControls conflict guards.
**Which functions to use, from the skills:** No Three.js skill loaded; use `DragControls` (`dragstart`, `drag`, `dragend`), `THREE.Box3`, collision helper functions.
**What I should see on my laptop:** I can left-drag shapes, but they stop at walls/gaps and cannot pass through other shapes. Tunable constants, e.g. `ROOM_COLLISION_GAP`, `SHAPE_COLLISION_GAP`.

### Step 8 — Update right-drag scaling to center-distance rule
**What to build:** Change right-drag scaling to the relative distance-from-shape-center-on-screen rule: dragging toward center makes smaller, dragging away makes bigger, with no jump on mousedown. Keep scaling proportional on X/Y/Z.
**Which functions to use, from the skills:** No Three.js skill loaded; use `Vector3.project(camera)`, pointer distance math, `THREE.MathUtils.clamp()`, `scale.setScalar()`.
**What I should see on my laptop:** Right-drag scales smoothly from the starting size; no sudden jump on press. Tunable constants, e.g. `SCALE_MIN`, `SCALE_DRAG_SENSITIVITY`.

### Step 9 — Enforce scaling collision and room bounding-box limit
**What to build:** During right-drag scaling, prevent the shape from overlapping other shapes and prevent its bounding box from exceeding the room bounds (with a small gap). If a scale would collide, keep the last valid scale.
**Which functions to use, from the skills:** No Three.js skill loaded; use `THREE.Box3`, `Box3.setFromObject()`, collision helpers, last-valid-scale logic.
**What I should see on my laptop:** A shape stops growing before it hits walls or another shape; it never becomes bigger than the room allows. Tunable constants, e.g. `ROOM_COLLISION_GAP`, `SHAPE_COLLISION_GAP`, `SCALE_MIN`.

### Step 10 — Re-clamp shapes on live window resize
**What to build:** When the browser window resizes, recalculate room dimensions to match the new aspect ratio and re-clamp/reposition/limit shapes so they remain inside the room and do not overlap after the resize.
**Which functions to use, from the skills:** No Three.js skill loaded; use existing `resize()` handler, room dimension updates, `THREE.Box3`, collision helpers.
**What I should see on my laptop:** Resizing the window changes room proportions; shapes stay inside bounds and remain non-overlapping after resize. Tunable constants, e.g. `ROOM_DEPTH_BASE`, `ROOM_COLLISION_GAP`, `RESIZE_RECLAMP_ATTEMPTS`.

### Step 11 — Add + / − UI and selection message
**What to build:** Add the top-right animation checkbox placeholder area if needed for layout spacing, and add round glassy pastel + and − buttons below the scene with a small on-screen message area. Style them to match your interface notes.
**Which functions to use, from the skills:** No Three.js skill loaded; use HTML/CSS for buttons/container/message, DOM layout/styling.
**What I should see on my laptop:** Two round, glassy, pastel + and − buttons below the scene, with a clean readable font and subtle shadow; a message area is present. Tunable constants, e.g. `BUTTON_SIZE`, `BUTTON_PASTEL_BG`, `BUTTON_SHADOW`, `UI_FONT`.

### Step 12 — Wire add-shape behaviour
**What to build:** Make + add a random cube/sphere/cone at a fixed small/medium size, random primary colour, and random non-colliding spot inside the room. Add the new mesh to scene, the raycast/DragControls target array, and any shape-tracking array.
**Which functions to use, from the skills:** No Three.js skill loaded; use shape factory/helper, `Math.random()`, collision helpers, `scene.add()`, array `push()`, `dragControls.objects`/target array updates.
**What I should see on my laptop:** Clicking + adds a valid random shape in a free spot; it can be hovered, clicked, moved, and scaled like the starting shapes. Tunable constants, e.g. `ADD_SHAPE_SIZE`, `SPAWN_ATTEMPTS`, `MAX_SHAPES`, `PRIMARY_COLORS`.

### Step 13 — Wire remove-selected behaviour
**What to build:** Make − remove the currently selected shape. If nothing is selected, show a small on-screen message like “Select a shape first.” Clear selection state and remove the mesh from scene, target arrays, and DragControls objects.
**Which functions to use, from the skills:** No Three.js skill loaded; use DOM message updates, `scene.remove()`, array `filter()/splice()`, selection state reset, `material.dispose()`/`geometry.dispose()` where appropriate.
**What I should see on my laptop:** − removes the selected shape. If nothing is selected, I see “Select a shape first.” No stale selection or missing raycast target remains. Tunable constants, e.g. `MESSAGE_TIMEOUT_MS`, `SELECT_MESSAGE_TEXT`.

### Step 14 — Add rotation toggle and pause-during-interaction
**What to build:** Add a top-right checkbox above the scene to toggle rotation/animation on/off (default on, freeze in place when off). Keep slow continuous rotation, but pause rotation during hover/drag/scale interaction when animation is enabled.
**Which functions to use, from the skills:** No Three.js skill loaded; use HTML checkbox input, DOM `change` event, animation loop conditionals, interaction state flags.
**What I should see on my laptop:** Shapes rotate slowly by default. Checkbox turns animation off/on and freezes in place. During interaction, rotation pauses and resumes after interaction if enabled. Tunable constants, e.g. `ROTATION_SPEED_X`, `ROTATION_SPEED_Y`, `ANIMATION_ENABLED_DEFAULT`.

### Step 15 — Add flowy pastel cursor streak
**What to build:** Keep the normal system arrow cursor and add a faint short delicate pastel flowy stabilized streak behind it on a transparent overlay canvas. Make sure the overlay does not block mouse interactions with the 3D scene or UI.
**Which functions to use, from the skills:** No Three.js skill loaded; use HTML canvas overlay, Canvas 2D context, pointer events, point smoothing, fade/alpha animation.
**What I should see on my laptop:** A short, smooth, pastel streak follows the cursor and fades quickly; clicks, drags, and buttons still work normally. Tunable constants, e.g. `TRAIL_MAX_POINTS`, `TRAIL_FADE_MS`, `TRAIL_LINE_WIDTH`, `TRAIL_COLORS`, `TRAIL_SMOOTHING`.

## Handoff instructions
- This project currently runs as a Three.js single-file app in `index.html`; `sketch.js` is a placeholder. Before building, confirm whether to update `AGENTS.md` to match this reality.
- Build one step at a time, test on laptop after each step, and do not move on until the current step is confirmed working.
- Preserve existing working behavior unless a step explicitly changes it: hover glow, click colour change, left-drag move, right-drag scale, and conflict guards.
- Keep tunable numbers at the top of the `<script type="module">` block in `index.html`.
- If a step reveals a design conflict (especially collision, resize re-clamping, or DragControls behavior), stop and resolve it before continuing.

## Assumptions
- The current project is a Three.js `index.html` app, not a p5-phone sketch; I kept the template headings but filled them for this project. The user asked for "sketch.js" in step formatting; I used `index.html` script/top-of-script constants because that matches the actual repo.
- No Three.js-specific skill is available in this environment; steps list "No Three.js skill loaded" and name the relevant Three.js/browser APIs.
- "Riskiest phone parts (permissions, sensors, keeping the screen on) early" does not apply because this is laptop-only; I placed risky logic early instead (room/collision/resize).
- "Check on my phone in a few minutes" does not apply; each step includes a laptop check.
- Primary colours assumed as red, blue, yellow unless you specify exact hex values.
- "Fixed small/med size" for + button assumed to be one size near small/medium; exact value left tunable.
- Room height and depth/base proportions are tunable; live resize recalculates to match browser window aspect ratio.
- Bounding-box collision is an approximation, especially for spheres/cones; acceptable for a design prototype.
- Gentle shadows may need tuning for performance/softness; shadow map settings are tunable.
- The cursor streak is an overlay effect and should not interfere with DragControls/raycasting.

## Changes
<!-- Yours. One line each time you change this plan, and why. -->
