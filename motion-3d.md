# 3D Motion & Animation Tools for Ballroom Dance

[日本語版はこちら / Japanese](motion-3d.ja.md) · [Back to Awesome Ballroom Dance](README.md)

Open-source tools for turning ballroom / Latin dancing into **3D motion data and teaching videos** — showing footwork, floor patterns, and body sway / rotation for the International Style 10 Dances. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

No single project covers all 10 dances yet. A practical pipeline is: **capture** (video → 3D motion) → **reuse ballroom motion data** where available → **render** (Blender or the browser) with footprints, sway arrows, and counts.

## Contents

- [Video to 3D motion (motion capture)](#video-to-3d-motion-motion-capture)
- [Ballroom & partner-dance motion data / research](#ballroom--partner-dance-motion-data--research)
- [Rendering & teaching videos](#rendering--teaching-videos)
- [Music-to-dance generation (reference)](#music-to-dance-generation-reference)
- [Suggested workflow](#suggested-workflow)

---

## Video to 3D motion (motion capture)

Extract skeletal motion (SMPL / BVH / FBX) from video of a teacher's demonstration. For sway, choose methods that recover torso tilt relative to gravity and the floor.

- [GVHMR](https://github.com/zju3dv/GVHMR) ![](https://shvyac.github.io/b/zju3dv/GVHMR.svg) - World-grounded human motion recovery from monocular video in gravity-view coordinates (SIGGRAPH Asia 2024); body tilt relative to gravity makes it well suited to visualizing sway.
- [WHAM](https://github.com/yohanshin/WHAM) ![](https://shvyac.github.io/b/yohanshin/WHAM.svg) - World-grounded 3D human motion and global trajectory from monocular video; useful for checking floor travel and step direction.
- [4D-Humans](https://github.com/shubham-goel/4D-Humans) ![](https://shvyac.github.io/b/shubham-goel/4D-Humans.svg) - Reconstructs and tracks multiple people in video with transformers (HMR 2.0); handles couples.
- [FreeMoCap](https://github.com/freemocap/freemocap) ![](https://shvyac.github.io/b/freemocap/freemocap.svg) - Free markerless motion capture with ordinary multi-camera setups; Blender export. Good for studio recording.
- [EasyMocap](https://github.com/zju3dv/EasyMocap) ![](https://shvyac.github.io/b/zju3dv/EasyMocap.svg) - Multi-view markerless motion capture toolbox for higher accuracy.

## Ballroom & partner-dance motion data / research

- [Dancing Points](https://github.com/PeizhuoLi/dancing-points) ![](https://shvyac.github.io/b/PeizhuoLi/dancing-points.svg) - Synthesizes full-body leader and follower ballroom motion from three-point VR input (Computer Graphics Forum 2026); releases motion-captured couple data in FBX (incl. cha-cha, foxtrot, Viennese waltz) and a [Unity playback project](https://github.com/PeizhuoLi/dancing-points-unity) ![](https://shvyac.github.io/b/PeizhuoLi/dancing-points-unity.svg).
- [Duolando](https://github.com/lisiyao21/Duolando) ![](https://shvyac.github.io/b/lisiyao21/Duolando.svg) - Follower motion generation for duet dance (ICLR 2024) with the DD100 duet dataset.
- [interDance_API](https://github.com/inter-dance/interDance_API) ![](https://shvyac.github.io/b/inter-dance/interDance_API.svg) - Rendering code for the InterDance duet dance dataset ([paper](https://arxiv.org/abs/2412.16982)).
- [BDD](https://github.com/matsuyhit/BDD) ![](https://shvyac.github.io/b/matsuyhit/BDD.svg) - Introduction to and analysis of the HASC Ballroom Dance Dataset.

## Rendering & teaching videos

- [Blender](https://github.com/blender/blender) ![](https://shvyac.github.io/b/blender/blender.svg) - Import FBX / BVH and render videos; with Python scripting add floor footprints, pelvis / head trajectories, spine-tilt (sway) arrows, and S / Q / & count captions.
- [three.js](https://github.com/mrdoob/three.js) ![](https://shvyac.github.io/b/mrdoob/three.js.svg) - Browser 3D library for interactive lessons (orbit camera, slow motion, loop a figure).
- [three-vrm](https://github.com/pixiv/three-vrm) ![](https://shvyac.github.io/b/pixiv/three-vrm.svg) - Use VRM avatars in three.js to present dance motion with a character model.

## Music-to-dance generation (reference)

These generate dance from music, but are trained mainly on solo street / pop dance (AIST++), so they do not produce correct 10-dance figures or sway. Use captured or motion-captured data for teaching material.

- [EDGE](https://github.com/Stanford-TML/EDGE) ![](https://shvyac.github.io/b/Stanford-TML/EDGE.svg) - Editable dance generation from music with diffusion (CVPR 2023).
- [Bailando](https://github.com/lisiyao21/Bailando) ![](https://shvyac.github.io/b/lisiyao21/Bailando.svg) - 3D dance generation with an actor-critic GPT and choreographic memory (CVPR 2022).

## Suggested workflow

1. Record the teacher's demonstration with 2–4 cameras (FreeMoCap) or one camera (GVHMR).
2. Import the exported motion into Blender.
3. Overlay footprints, sway angle, and counts.
4. Render one video per dance and figure.
