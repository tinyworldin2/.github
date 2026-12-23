# Two Waves

[Watch the 30-second film](https://raw.githubusercontent.com/tinyworldin2/.github/main/media/two-waves.mp4) · [Download the MP4](https://github.com/tinyworldin2/.github/raw/refs/heads/main/media/two-waves.mp4) · [Film library](https://tinyworldin2.com/)

The first wave breaks at Manly. The second starts at the surfer’s elbow. Each shot below shows a different part of the rendering or animation work behind Tiny World in 2 Minutes.

## The first wave

![At the moving boundary, the same crest appears as both a cyan triangle mesh and shaded water.](media/mesh.webp)

**00:00–00:06 · Surface geometry**

A grid of 226 by 154 cells bends forward at the crest. Two triangles per cell give **69,608 triangles per frame** for the breaking water surface alone. The board, surfer and spray are separate. The wireframe follows the animated mesh as it folds over. The wave is choreographed procedurally.

## The second wave

![Four markers on the arm show the shoulder, elbow, wrist and palm direction.](media/arm.webp)

**00:06–00:10 · Character motion**

Look for the hand rising on the surfboard just before the cut to the ferry. On deck, the elbow leads the motion. The forearm swings, the wrist follows and the fingers open. The dots trace the projected shoulder, elbow, wrist and a point along the palm. The joints come from the pose used to draw the character.

## Water and ice

![Tiny skaters cross the reflection of the buildings surrounding the rink.](media/ice.webp)

**00:10–00:14 · Reflections**

Watch the ferry’s windows ripple below the hull. The Sydney renderer mirrors geometry across the water plane, draws it into a smaller buffer and offsets the reflection samples as the water moves. At the cut to New York, the building’s reflection stays steady as skaters cross it.

## The depth buffer

![On the left the towers are in colour. On the right, cyan and navy show their distance from the camera.](media/depth.webp)

**00:14–00:18 · Visibility**

In Singapore, the towers rise while the camera moves. At each pixel the rasterizer keeps the depth of the nearest visible surface. Here the same depth values are mapped to bright cyan in the foreground and dark blue in the distance. The wipe reveals the shaded view from the same camera.

## Nightfall

![Light spreads through the branches of a tree above the ice rink.](media/lighting.webp)

**00:18–00:26 · Lighting and camera movement**

One star flares. Rows of lights climb the tree. The camera pulls back until the tree becomes a small point in the Manhattan skyline. The last cut returns to Sydney, where the bridge and the Opera House appear twice, above and below the waterline.

![Sydney Harbour at dusk, with the bridge and Opera House reflected below.](media/dusk.webp)

---

**Production notes**  
TinyWorld Engine uses an in-house C++20 CPU rasterizer for these scenes. The wireframe, joint markers and colourised depth view were rendered for this short. Selected shots are retimed. The illustrations simplify geography and motion.

The 30-second edit contains 720 frames at 1920 × 1080 and 24 fps, with an original stereo score. The playback rate describes the finished film. Rendering is offline.

A Tiny World in 2 Minutes production with AI assistance in development, editing and music. [Rights and permissions](COPYRIGHT.md).
