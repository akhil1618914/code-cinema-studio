# CODE CINEMA — Operating Plan

## Mission
Build CODE CINEMA into a code-driven short-form video studio for cinematic stories, with both 2D and 3D production.

## Production architecture
- Remotion is the timeline and final-render system.
- Keep 2D and 3D composition paths separate so one does not break the other.
- Share reusable systems where practical: timing, audio, transitions, captions, delivery settings and render checks.
- Keep project-specific assets under `public/projects/<project-name>/`.
- Keep reusable engine code under `src/engine/`.
- Preserve existing compositions unless a tested replacement is explicitly approved.

## 2D workflow
1. Organize character poses, backgrounds, props and overlays in the project asset folder.
2. Build scenes as timed Remotion layers.
3. Animate position, scale, opacity, camera movement and effects with frame-based code.
4. Preview key frames, then render the complete composition.

## 3D workflow
1. Use Three.js / React Three Fiber and the compatible Remotion Three integration.
2. Keep models, textures and environment assets inside the relevant project folder.
3. Validate model paths, lighting, camera framing and render compatibility before full renders.
4. Use Blender or other modelling tools when a scene needs custom 3D assets.

## Quality gate before delivery
- Confirm the composition is registered and appears in Remotion Studio.
- Check all referenced media and audio files exist.
- Render a still frame and inspect it.
- Render a short test segment before a full export.
- Check portrait dimensions, safe margins, readable text, audio levels and ending frame.
- Do not mark a render successful until the command completes and the output file is verified.

## Instagram publishing workflow
1. Prepare the final MP4, cover, caption and hashtags.
2. Check aspect ratio, duration, audio and export quality.
3. Present the post details for owner approval.
4. Schedule the approved Reel through Metricool.
5. Verify that the scheduled post appears in the planner.
6. Do not publish unapproved drafts.

## Growth review
For each Reel, record:
- Views and accounts reached
- Likes, comments, saves and shares
- Average watch time and retention, when available
- Three-second view rate and skip rate, when available
- Profile/follower outcomes, when available

Use the data to test one or two changes at a time:
- Stronger first 1–3 seconds
- Faster setup and clearer story stakes
- Better cover/title readability
- Captions and Telugu/English language mix
- Ending/CTA and loop quality
- Publishing time

Avoid drawing conclusions from a single Reel. Compare multiple Reels with similar formats and review performance over time.

## Current connected workflow
- GitHub repository: `akhil1618914/code-cinema-studio`
- Instagram brand connected through Metricool: `codecinema_official`
- Brand timezone: `Asia/Calcutta`

## Safety and change management
- Keep existing project files intact.
- Add new engines, compositions and assets in separate paths first.
- Inspect diffs and test before replacing existing files.
- Never expose access tokens, private account identifiers or credentials in source files or logs.
