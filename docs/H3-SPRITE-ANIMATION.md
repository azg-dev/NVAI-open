# H3 sprite animation: Comfyui-H3Anim (thread notes, 2026-11-30)

Extract of r/StableDiffusion thread
["Messing around with sprite animation in Minimax H3"](https://www.reddit.com/r/StableDiffusion/comments/1y83go9/messsing_around_with_sprite_animation_in_minimax/)
(u/scooglecops, 292 upvotes, 61 comments, video post), kept here because it is the natural downstream
of this fork's draft → cull → finish → H3 workflow: instead of feeding one finished frame to H3 for a clip,
feed a character sheet and get animation frames back for a sprite sheet.

Repo: [Ercelcan/Comfyui-H3Anim](https://github.com/Ercelcan/Comfyui-H3Anim), public, **Apache-2.0**
(license changed during the thread when asked). Latest upstream commit seen 2026-11-30:
`d22b8a376db456d385c2b0b1eaf5ccba22f2b69e`. **Repo not audited.**

## What it does (from the post)

- A ComfyUI custom node, vibe-coded by the author. A character sheet from Qwen-Image 2.1 goes in, a
  2-second animation comes out, frames are extracted, and a JSON gives the slice coordinates to build the
  sprite sheet.

## Comment findings (about 20 of 61 kept)

- **More presets:** feed `presets.json` to any LLM and ask for more prompts, then reload ComfyUI. One user
  shared a good combat-animation prompt.
- **More control:** ControlNet (canny + skeleton) gives more precise poses and full 360 directions. OP says
  H3 is more automated. Skeleton motion can be captured from a reference video, no manual rig.
- **Transparency:** BiRefNet matting (MIT).
- **Open issues:** frame count varies per animation; the character bounces vs the source video (onion-skin
  alignment suggested); loop seams need weight shift. OP added a seam-% fix.
- One user is building the same with Qwen Image 3.5 and is stuck on generating the poses.
- Dropped: reactions, a downvoted empty comment, media-only replies. 5 of 61 comments deleted or unrenderable.

## How it fits the culling workflow

In this fork's workflow, step 4 sends one finished 1024 frame to MiniMax H3 image-to-video. For sprite work,
Comfyui-H3Anim takes the character sheet instead and automates the frames + slice JSON, so the Jeveration
draft → cull stage is still the cheap place to choose the composition before any H3 time is spent.
