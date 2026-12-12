[← All AI guides](../README.md)

# GPT-6.3 Astra, Higgsfield and Blender — four 3D animation tests

By Grayson Ho · Sources checked 12 December 2026

Start with the whale. Pause the shot as the screens separate. If you can still follow one whale from the left edge to the right, the effect works.

This is my breakdown of [Nate Herk’s four demos](https://www.youtube.com/watch?v=c8Y0PckYY-s&t=352s). His [short version](https://www.instagram.com/p/Dg05bJIJU04/) credits Higgsfield as the sponsor of the creative demos. I wrote the prompts below to help you try the techniques with your own footage. The settings are starting points. I haven’t independently rendered these four scenes.

## Set up a small test

1. Use a short clip you have permission to edit. For a new one, open [Higgsfield image to video](https://higgsfield.ai/image-to-video-ai), upload a still and describe one action. For the whale, try “Locked underwater camera. One whale swims slowly from left to right across the full width. Keep the water clear and the lighting steady.”
2. Save the clip as `source.mp4` in a fresh project folder. Open that folder in [Codex](https://openai.com/codex/) and select GPT-6.3 Astra if available. You can check [OpenAI’s model notes](https://help.openai.com/en/articles/9624314-model-release-notes) for availability.
3. Install [Blender](https://www.blender.org/download/) and tell Codex which version you have. Paste the starter prompt and **one** of the scene prompts below. You can pass the clip between tools as a file.

> Inspect source.mp4 and report its frame rate, dimensions and duration. Use up to three seconds of it. Build a new editable Blender scene in this folder. Keep the original file untouched. Save a new .blend file, a low-resolution preview and three stills from the beginning, middle and end. If you can’t run Blender here, give me a Blender Python script I can review, explain how to run it in the Scripting workspace and tell me which steps remain untested. Stop before any paid generation or full-resolution render.

## 1. One whale across 15 screens

> Arrange 15 equal screens in five columns and three rows. Map a different rectangle of the same movie onto each screen. Give every screen the same playback clock. Start close to the center screen. Pull back until the full wall is visible, then let the screens drift apart. Keep each screen’s original slice attached as it moves.

**Check** the frame just before the screens separate. If you see 15 small whales, ask Astra to give each panel one fifth of the movie’s width and one third of its height. If the whale breaks at the seams, check row order and frame offset before changing the camera.

## 2. A blink built from metal pins

Use a close-up with a single blink and a steady camera. Nate’s reel labels the finished grid as 20,736 pins.

> Start with a 64 × 36 grid. Instance one brushed-metal pin at every point. Sample the corresponding pixel of each video frame and use brightness to drive pin depth. Expose depth range and smoothing as controls. Show the eye head-on, then rotate the camera slightly so I can see the pins move. Keep the blink synchronized with the source.

**Check** the first fully closed frame beside the original. Reduce smoothing if the eyelid lags. Once the motion reads, try 192 × 108 for 20,736 pins. Blender’s [Instance on Points](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances/instance_on_points.html) lets you reuse one pin shape across the grid.

## 3. A horse with a trail of earlier frames

> Use a side view of a galloping horse against a plain background. Keep the current silhouette black. Place eight earlier silhouettes behind it, each sampled two frames before the next. Offset them along the depth axis. Change the colors from blue through white to red as the samples get older. Orbit just enough to reveal the spacing.

**Check** the hooves. Each layer should capture a different phase of the stride. If they all match, inspect the sampled frame numbers. If the legs merge, reduce the number of layers.

## 4. A watch that opens around a sun

> Use a short sun clip as an emissive texture on a circular dial. Build a simple watch around it with separate objects for the case, hands, glass and rings. Start face-on. Rotate to a three-quarter view as the parts separate along the dial’s local axis. Hold the sun steady, then reassemble the watch. Keep the first and last poses identical.

**Check** the middle frame. The sun should stay visible through the rings. If it disappears, hide the glass and test the camera angle before changing the lighting.

## Turn the test into a short video

Put the source and the preview side by side first. After the timing matches, try this editing prompt with your narration and renders.

> Make a 1080 × 1920, 30 fps review cut. Open on the clearest movement. Time each reveal to the words that describe it. Show the source beside the render long enough to compare them. Trim dead air without cutting consonants. Add one quiet accent on the main reveal. Export a separate MP4 and list the source files and time ranges you used.

Watch once muted and once with headphones. Can you follow the whale, see the blink close, distinguish the hoof positions and see the sun while the watch opens? Fix the first missed detail before spending time on a larger render.
