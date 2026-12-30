# Movement upgrade: from a stiff puppet to a living body

Read this when a 3D character already moves but looks wrong: "robot gibi yürüyor",
"ayakları kayıyor", "animasyon çok sert", "the jump feels weightless".

"Make it smoother" does not say what is wrong. Name the fault, fix that one, look
again.

**Not this file:** the character has no animations yet →
[Mixamo or the Blender skills](./studio-pipeline-setup.md#mixamo-ready-made-animations-for-a-humanoid-character).
A hit needs shake, sound or a short freeze → `game-feel`. The scene looks plain →
[visual-upgrade.md](./visual-upgrade.md).

## Before you start

1. **Do the controls feel right with a plain capsule?** If not, fix speed, jump and
   gravity first. Animation does not repair bad controls.
2. **Watch it from the side, in slow motion** (`Engine.time_scale = 0.25`), or ask the
   user for a short recording. Remove the slow motion afterwards.
3. **Name the one or two faults that disturb most.** Do not recite all fifteen. A small
   or low-poly game often needs only steps 2, 7, 9 and 13.
4. **Where is the fix?** *Clip* means the animation itself: Blender, or a better clip.
   *Godot* means the clip is fine and the game plays it wrongly.

## The fifteen terms

| # | Term | You see | Fix in | How |
| :--- | :--- | :--- | :--- | :--- |
| | **Walk and run** | | | |
| 1 | Gait | Feet land flat, all steps alike | Clip | Heel first, then toe; the body sinks a little on each step |
| 2 | Foot locking | Feet slide on the ground | Godot | Match the clip's speed to the real speed (`AnimationNodeTimeScale`), or use root motion. On slopes: `TwoBoneIK3D` for each leg |
| 3 | Counter-rotation | The upper body is a block | Clip | Shoulders turn against the hips |
| 4 | Overlapping action | Hair, cape or tail is stiff | Godot | `SpringBoneSimulator3D`; those parts need their own bones |
| 5 | Additive lean | Turns like a chess piece | Godot | A lean pose on top of the run: `AnimationNodeAdd2` |
| 6 | Stride warping | Running is only a fast walk | Godot | `AnimationNodeBlendSpace1D` from walk to run by speed; change the clip speed only a little |
| | **Jump** | | | |
| 7 | Anticipation | Takes off from nothing | Clip | A very short crouch. The jump itself starts at once, or the controls feel late |
| 8 | Hang time | Goes up and down like a lift | Godot | Less gravity near the top, more on the way down |
| 9 | Landing recovery | Lands like a statue | Both | A short knee bend with `AnimationNodeOneShot`; the player can already move |
| | **Obstacles** | | | |
| 10 | Motion warping | Hands or body go through the rail | Godot, own code | While the clip plays, move the body to a `Marker3D` on the obstacle |
| 11 | Surface normal | Stands crooked on walls or slopes | Godot | Turn the model to `get_floor_normal()` or `get_wall_normal()` |
| 12 | Hand IK | The hand misses the ledge or handle | Godot | `TwoBoneIK3D` with a target on the ledge; raise `influence` slowly |
| | **Fight** | | | |
| 13 | Inertialization | Moves jump from one to the next | Godot | A cross-fade does most of it: `xfade_time` on the state transitions; try 0.1 to 0.2 seconds |
| 14 | Kinetic chain | Only the arm hits | Clip | Feet, hips, shoulders, arm, weapon: one after the other |
| 15 | Active ragdoll | The enemy feels no blow | Godot, own code | Start with a hit clip. Later `PhysicalBoneSimulator3D` for some bones, with `influence` back to 0 |

**No ready-made node:** we found none for motion warping, stride warping or
inertialization in the Godot 4.8 docs; the table gives the simple way. The names are
common in other engines, so a tutorial may show a button that Godot does not have. A
full active ragdoll is a project of its own: not for a first game.

## After each step

- One step at a time. Compare with a recording from the same camera.
- **The controls come first.** If a step makes the game answer later, shorten the
  animation, not the reaction.
- `TwoBoneIK3D` also needs a pole target, or the knee can bend the wrong way.
- Check with the real speed, a slope, a stair and a sudden stop. Then the user tries it
  with `F5`: whether it feels right is their decision.

*Node names checked with the Godot 4.8 docs on 2026-12-30. The list of terms is inspired
by a video by [@ali.builds.things](https://www.instagram.com/ali.builds.things/) on
Instagram; explained in our own words for Godot.*
