# rea-video

A single-file skill to reverse-engineer any video, shot by shot, and remake it as your own content.

No install. No plugin. No CLI required.

Paste this file into Claude Code, Antigravity, Muse, or any agent that can see images, attach a video file, and say: `Break down this video using rea-video.md`

Source: adapted from JuneYaooo/rea-video (Apache 2.0). The original is an agent plugin/CLI. This file keeps the same workflow, taxonomy, and output format, but runs as a plain prompt + checklist, so you can use it anywhere without installing anything.

---

## 1. What this does

For one video, answer clearly:

1. How was each shot made? Filmed, AI-generated, coded, 3D, or something else?
2. What is layered on top? Subtitles, text, stickers, picture-in-picture, captions.
3. What real material do you need to remake it? Your own photos, screen recordings, product shots.
4. How does the sound work? Voice, music, sound effects, and whether cuts land on the beat.
5. If it was filmed, how was it shot, lit, graded, and edited?
6. How do you remake it with your own subject, product, and voice, keeping the structure but not copying the footage?

Core rule: every conclusion needs evidence. If you are not sure, say so, give a probability, and say what is missing. Never invent a confident answer. Example: `Live or AI: uncertain, leaning AI 70%, need original file to check noise and frame cadence.`

Do not repost or reuse someone else's footage, music, characters, or likeness. Learn the structure, pacing, and technique, then remake it with material you have rights to.

---

## 2. When to use it

Use this when you share a reference video and ask:

- How was this video made?
- Is this AI or filmed?
- What footage / tools did they use?
- How do I remake it / make a similar one?
- How does this magic trick / twist / highlight work?
- Break down my competitor's video

Reply in the user's language. For KiranBuildsWithAI, that is plain, beginner-friendly English. Explain technical terms simply. No em dashes in Threads/Reels copy.

---

## 3. What you need

Minimum:
- The video file itself. Original file is best.
- An agent that can see images / frames. That agent is your vision model.

Optional, improves accuracy:
- ffmpeg (for shot detection, frame extraction, audio split)
- Python 3.10+ (only if you want to run the original CLI later)
- A video-capable model like Gemini, if the agent cannot see images well

Platform downloads (Instagram, TikTok, YouTube Shorts) are recompressed. That wipes out noise and metadata evidence, so accuracy drops without a visual check. On original files, tools alone are usually enough. On recompressed files, always do a visual review.

Do not use missing metadata as proof it is not AI. Platform transcoding often clears metadata.

---

## 4. The 11 shot types

Pick one per shot. Do not judge by style alone. Cartoon 3D can be AI video or Blender render. Check for warping, flicker, and unstable geometry.

1. Live footage - filmed with a camera
2. Film / TV clip - movie, TV, short drama footage cut in
3. AI video - text/image-to-video generation
4. Avatar / digital human - portrait driven by audio, lip-sync
5. 3D render - Blender / C4D, etc.
6. 2D animation
7. Stop-motion
8. Code / template render - kinetic type, UI demo, charts, slide cards, motion graphics made in code
9. Screen recording / screenshot
10. Still image with push/pull - Ken Burns style movement on a photo
11. Static frame

For live shots, also check for AI edits and note them in `ai_edits`:
face swap, lip-sync, stylisation, outfit change, background change.

For 2D animation, stop-motion, and film clips, tools cannot detect them reliably. You must judge visually.

---

## 5. Workflow: 4 steps

### Step 0 - Look first, then split

Watch the whole video once. Note the hook in the first 3 seconds, the story, and the ending CTA.

Then split it into shots. A shot is one continuous camera take, from one cut to the next.

If you have ffmpeg, use it to help:

```bash
# Get basic info
ffprobe -v error -show_entries format=duration,size -show_entries stream=width,height,r_frame_rate,codec_name -of default=noprint_wrappers=1 video.mp4

# Detect cuts (tune threshold if needed)
ffmpeg -i video.mp4 -vf "select='gt(scene,0.4)',showinfo" -f null -

# Extract one frame per second for a contact sheet
ffmpeg -i video.mp4 -vf fps=1 frames/frame_%03d.jpg

# Extract key frames for a specific shot, e.g. 12.3s to 13.1s, every 0.1s
ffmpeg -i video.mp4 -vf "select='between(t,12.3,13.1)'" -vsync 0 check_%03d.jpg

# Split audio
ffmpeg -i video.mp4 -vn -ac 1 audio.wav
```

If you do not have ffmpeg, work from frames the agent can see, and from the video itself.

### Step 1 - Gather evidence per shot

For each shot, collect:

Visual evidence:
- Frame cadence: does motion look like 24/25/30fps, or interpolated?
- Sensor noise: real camera noise vs clean AI look?
- AIGC / AI tags in metadata, if present
- Hands, text, physics: warped hands, fake text, impossible movement, objects appearing/disappearing
- Geometry: does the room, face, or product stay consistent across frames?
- Lighting and shadows: consistent direction, or shifting?

Audio evidence:
- Voice: human or TTS / AI voice?
- Music: AI-generated song or library music? Style, BPM, key, sections
- Sound effects: what sound, at what second, on what visual event?
- Do cuts land on the beat?

Editing evidence:
- Cut points, in seconds
- Cut type: jump cut, push-in cut, cutaway, match cut
- Speed: normal, slow motion, timelapse
- Text on screen: what, when, colour, outline, highlight, entrance

Real material:
- Embedded real pixels: live footage, photos, screenshots, screen recordings inside the video. You must get the original file to remake these.
- Reference material: a product, logo, or person appearing in an AI/3D shot. You need a reference image for this, not the original footage.

### Step 2 - Decide, with confidence

For each shot, write:

```
Shot 3 | 00:07.2 - 00:09.8 | 2.6s
Type: AI video (85%)
Evidence: clean skin with no sensor noise, background warps behind the hand at 00:08.4, text on the shirt is gibberish.
What it shows: woman holding a phone, overhead shot, product in centre.
Reverse prompt: overhead product demo, woman's hands holding a black phone, plain rug background, soft daylight, slow push-in, 9:16
Remake: AI generation, 1 generation, use my product photo as reference.
```

If two types are close, list both with probabilities and say what would settle it.

Visual review is mandatory if you can see images. Do not answer "live or AI" without looking at frames. Check:
- The storyboard / contact sheet first for overall feel
- Low-confidence shots, frame by frame
- The same character / scene across shots: is it the same person, or does the agent call them different names?
- Performance: main emotion, intensity, visible expression and movement, speaking tone, for shots with a person performing

For live / talking-head / tabletop / vlog / product shots, also fill in:
- Shot size: close-up, medium, wide, overhead
- Camera: position, angle, tripod or handheld or selfie, static or moving
- Speed: normal, slow-mo, timelapse
- Light: main light direction, soft or hard, light ratio, colour temperature, fill light, rim light, background light, indoor or outdoor
- Grade: natural, teal-orange, film, black and white, dark, bright, colourful
- Edit rhythm: jump cuts, push-in cuts, cutaways

For AI / 3D shots, give the same light description, but label it "for the generation prompt, not a shooting plan".

### Step 3 - Plan the remake

Do not merge shots to fit a model. Keep the original timeline.

Group shots by how they will be remade:
- Film it: live shots. Give a shooting plan, not just "use AI to approximate it".
- Generate it: AI shots. Give one prompt per shot / generation unit.
- Code it: code/template shots. Give a Remotion / HTML motion plan.
- Record it: screen recording shots. List exactly what to record yourself.

Batch AI shots by what your model can actually do: max clip length, multi-shot support, how many reference images it takes. Check the model's current official docs before you finalise prompts. Do not assume last month's limits still apply.

Remake intent template:

```yaml
model: MiniMax H3  # or Seedance, Veo, Kling, Runway, etc. - use what the user names
generate: ai  # ai = only AI shots, live shots get a shooting plan. all = regenerate everything
swaps:
  - from: original presenter
    to: Kiran, 30s, short hair, dark t-shirt, same framing
  - from: original product
    to: my product / tool / screenshot
    image: /path/to/product.jpg
adapt:  # change actions that do not work for the new subject
  - at: 7.5
    source: hands pull open a zip-free vest
    why: new jacket has a zip to the chest, it cannot open like that
    now: hands pinch the zip sides and show the fabric, zip stays closed
```

Adapt rule: swapping the subject is not copying the action. Check each action against the new subject. Does it have that part? Does its current state allow it? Is the weight/material right? If not, rewrite the action, keep the arm movement if you can, or drop the action. After generation, check frames at those seconds.

For code shots, rebuild with a real framework, not a video model:
- Remotion, HyperFrames, or plain HTML/CSS/JS motion
- Use the original rhythm, text, layout, and motion timing from the breakdown
- Text in a code render is part of the picture, not an overlay layer

---

## 6. Output format

Always deliver two layers: a short human report, and a detailed VIDEO.md-style breakdown.

### A. Human report (give this first)

1. One-line verdict: what type of video is this, in one sentence?
2. What it is about, main characters / scenes / props, and the story line
3. The hook: how the first few seconds grab attention
4. Highlights: 2-4 things that make it work, with timestamps and why they work
5. Remake plan: grouped by filming / generation / code / recording, with call count and what to feed each time
6. Shot table (see below)
7. Packaging and sound
8. Real material checklist: what you must supply yourself
9. Uncertain points: what is still "to confirm" and how to confirm it
10. Tools you can use to remake it

Do not paste a huge JSON breakdown into chat. Keep that in a file.

### B. Shot table (one line per shot, then one file/section per shot if needed)

| # | Time | Dur | Type | Confidence | What happens | Remake |
|---|---|---|---|---|---|---|
| 1 | 00:00.0-00:02.1 | 2.1s | Live | 95% | Hook, face to camera, "Stop doing X" | Film it, tripod, eye level |
| 2 | 00:02.1-00:05.4 | 3.3s | AI video | 80% | Product spins on table | Generate, 1 clip, product ref image |
| 3 | 00:05.4-00:09.0 | 3.6s | Code | 98% | Kinetic type, "3 steps" | Remotion, same timing |

Then expand each shot only when the user asks, or in the VIDEO.md file:
- Description, narrative role (grab attention / give context / add info / give evidence / twist / give conclusion / call to action / set mood)
- Evidence list
- Camera, lighting, grade
- Reverse prompt (for AI shots)
- Shooting plan + gear list (for live shots)
- Text, stickers, sound effects in that shot

### C. VIDEO.md structure (for the file output)

```
VIDEO.md
- Card: title, duration, shot count, main types, hook, verdict
- Overview: story, characters, scenes, props, visual style
- Map: timeline.md, shots/001.md, audio.md, packaging.md, look.md, remake.md
- timeline.md: one line per shot
- shots/001.md: one file per shot, with frames
- audio.md: voice, music, SFX
- packaging.md: subtitles, text, stickers, PiP
- look.md: camera, lighting, grade, edit rhythm
- remake.md: remake plan, prompts, swaps, adapt list
```

Keep what is seen on screen separate from what is inferred. Mark inferred keys with `~`.

---

## 7. Packaging and sound checklist

Subtitles / text:
- Every line, with start and end time
- Colour, outline, background box, font size, keyword highlights
- Entrance: pop, slide, typewriter, fade
- Export as SRT / ASS if needed

Stickers, emoji, GIFs, picture-in-picture:
- What it is, where it sits, how long it stays
- Is it an overlay, or part of the scene?
- What sound effect lands when it appears?

Music and SFX:
- Voice: human or AI? If AI, which style?
- Music: style, BPM, key, sections, AI song or library? If it is an AI music video (a full sung song), it is probably AI. If it is a normal video with background music, it is probably library, but AI-workflow videos often use Suno. Mark "to confirm" and say how to confirm.
- SFX list: time, type, what visual event it matches
- Are cuts on the beat? Yes / no, with examples

Magic / highlights (only when asked, or for magic videos):
- Find the reveal frame by frame: initial state, method, change moment, reaction
- Write 3-6 steps. The change is often earlier than the reveal or the reaction.
- Only draw a red circle when you are sure.

---

## 8. Competitor scorecard (for KiranBuildsWithAI)

Use this after the breakdown, to turn a competitor video into your version.

Fill this in for every competitor video you analyse:

- Competitor / handle:
- Video link:
- Duration, shot count, avg shot length:
- Hook (first 3 seconds, exact words):
- Promise / payoff:
- Structure: Hook > Problem > Demo > Proof > CTA
- What made it work (top 3):
- What was weak / missing:
- Caption style:
- Music BPM / mood:
- CTA: what they ask for, where, exact words
- My swap: my tool / topic / product instead of theirs
- My hook rewrite (same structure, my words):
- My CTA rewrite: keep the "comment PROMPT" style that works for you, if it fits

Your proven winners, from your own data:
- AI fashion / clothing demos with a "comment PROMPT" CTA drive comments. Example: Oct 7 Claude Opus 5.5 + Higgsfield build, 17,152 plays, 671 comments.
- Claude how-to Reels drive views. Example: Nov 1 Claude for Instagram content Reel, 29,385 plays.
- Use this file to find competitors doing the same two formats, then copy their pacing and hook structure, not their product or script.

Make similar, not same:
- Keep: hook formula, length, shot count, pacing, caption timing, music energy, CTA placement
- Swap: tool, topic, example, product, your voice, your face / screen, your CTA word
- Rewrite the script in your own words, using your own demo

---

## 9. Copy-paste prompts

Use these with this file attached:

Break down a competitor:
```
Break down this video using rea-video.md.
Give me: 1-line verdict, hook, shot table, packaging, sound, and a remake plan.
Keep the structure, do not copy their footage or script.
My swap is: [your tool / product / topic]. My style is KiranBuildsWithAI, plain beginner English.
```

Make my version:
```
Using the breakdown above, write my version.
Same hook structure, same shot count and pacing, same CTA placement.
Swap in my topic: [topic].
Write the script in my voice, plain English, technical terms explained simply.
Give me the shot list, the on-screen text, and the AI prompts / filming plan for each shot.
```

Check a single shot:
```
Is shot [number] live or AI? Give evidence, confidence, and what would confirm it.
Give me the reverse prompt for that shot only.
```

---

## 10. Do not do

- Do not judge by style alone.
- Do not count text inside a code render as an overlay. That text is the picture itself.
- Do not list the user's real material as "can be AI generated". If it is a real screenshot / photo / screen recording, they must supply it.
- Do not treat missing metadata as proof it is not AI.
- Do not call a paid generation tool before the user confirms.
- Do not claim a video is fully live / fully AI when one shot failed or is uncertain.
- Do not reuse their footage, music, characters, or likeness.

---

## How to use this file

1. Save it as `rea-video.md` in your project, or in Claude Code / Antigravity as a skill file.
2. Drop a competitor video file in the same chat / project.
3. Paste one of the prompts in Section 9.
4. Save the breakdown output as `VIDEO.md` next to the video, so the next agent can read only what it needs.

That is the whole skill, in one file.
