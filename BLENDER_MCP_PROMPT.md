# Blender MCP prompt: photo → cycling avatar (GLB)

Copy everything in the block below into your Blender MCP client (Claude, Cursor, etc.) with the Blender MCP server connected.
Attach 1–3 photos: one front view, one side view, and optionally a full-body shot.

---

```
You are controlling Blender through the Blender MCP. Build a stylized low-poly 3D avatar of the person in the attached photos, ready to sit on a bicycle in a three.js web scene. Work step by step and check your result with viewport screenshots after each stage.

GOAL
A friendly, stylized (not photoreal) character that resembles the person: same hair style and colour, skin tone, face shape, glasses/beard if any, and clothes (use their outfit colours; add a cycling helmet and a small backpack in a bright colour).

STYLE
- Low-poly, flat-shaded or simple PBR materials, no textures larger than 1024x1024.
- Total budget: under 15,000 triangles, under 6 materials.
- Clean topology, applied transforms (scale 1, rotation 0), sensible object names (Avatar_Body, Avatar_Head, Avatar_Hair, Avatar_Helmet, Avatar_Backpack, ...).

POSE AND SCALE (important, the web scene depends on it)
- Real-world scale in metres. Sitting height from seat to top of helmet: about 0.85 m.
- Seated cycling pose: hips on a bike saddle, torso leaning forward about 25 degrees, both arms reaching forward to handlebars (hands about 0.45 m in front of and 0.35 m below the shoulders), knees bent, feet on pedals (one foot forward and down, one back and up).
- Origin of the exported model = the centre of the hips where they touch the saddle.
- Model faces -Z in the glTF export (that is -Y forward in Blender before export if you use the default Y-up conversion). Up is +Y in the glTF.
- Do NOT include the bicycle. Avatar only.

RIG AND ANIMATION (optional but preferred)
- Add a simple armature: hips, spine, chest, neck, head, upper/lower arms, upper/lower legs, feet.
- Create one looping action named "Ride" (48 frames at 24 fps): legs pedal in a smooth circle, torso bobs slightly, head steady.
- If you cannot rig it, skip the animation and keep the static seated pose.

EXPORT
- Select only the avatar (and its armature). Export as glTF Binary (.glb) with: Apply Modifiers, +Y Up, include animations, no cameras, no lights.
- Save as: /Users/<me>/skyline-portfolio/avatar.glb
- Report the triangle count, material count, bounding box size and the exact export path.

REVIEW
After export, render a front view, a side view, and a 3/4 view and show them to me so I can request changes (hair, outfit colours, proportions) before finalising.
```

---

## How to use the result

1. Save the file as `avatar.glb` in `/Users/aeiyankhan/skyline-portfolio/` (or open `ride.html?avatar=yourfile.glb`).
2. Refresh http://localhost:8765/ride.html. The page tries `avatar.glb` first, and falls back to the built-in rider if it isn't found.
3. If your avatar sits too high or low, change the line `avatarRoot.position.set(0,.95,.27)` in `ride.html` (x = left/right, y = height, z = forward/back). The saddle is at about (0, 0.95, 0.27).
4. If the model has an animation clip with "ride", "pedal" or "cycle" in its name, it plays faster as you ride faster. Otherwise it plays the first clip.

If you send me your .glb, I can fit it to the bike for you.
