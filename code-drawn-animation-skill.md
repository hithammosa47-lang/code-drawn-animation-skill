# Code-Drawn "What If" Animation Skill

**Author: Haitham Hashim Abdulrhman (هيثم هاشم عبد الرحمن)**

## Purpose
Produce a complete animated story video — research, packaging, script, voice, timed storyboard, scenes, render, thumbnail, and description — through one repeatable pipeline, using code-drawn animation where it is cheaper and more controllable than AI video generation, and AI clips only where code cannot carry the scene.

## Core truth
The format works because of packaging and pacing, not rendering power: a second-person premise the viewer steps into, one recurring character, a new consequence every few seconds, and scenes timed to a finished voice track. Code-drawn scenes never drift in identity, never invent extra fingers, and re-render for free — but they look flat next to cinematic AI clips. Choose per scene, not per project.

## 1. Packaging before production
- Write the title first: one premise, second person, a concrete loss or gain. If the title is weak, no scene saves the video.
- Sketch three thumbnail options before scripting: one character, one oversized object or consequence, three words maximum, readable at phone size.
- Promise check: the first 15 seconds must start delivering what the title promised. List the three payoffs the viewer is waiting for; the script must pay all three.

## 2. Topic research (30–45 minutes, capped)
- Watch or scan 5–10 existing videos on the premise. Note their opening scene, their repeated scenes, and their ending.
- Ban the repeated scenes. Write at least two scenes nobody else used.
- Collect 2–3 documented facts that can live inside story scenes. Facts enter as consequences the character feels, never as a lecture block.
- Stop researching at the cap. Research is seasoning, not the meal.

## 3. Script written for voice and picture together
- Second person throughout. The viewer is the character.
- Budget words by duration: roughly 130–150 spoken words per minute in Arabic narration; a 10-minute video is about 1,300–1,500 words. Count before recording, not after.
- Every 20–30 seconds: a new consequence, a raised stake, or an open question. No scene exists only to explain.
- Each script line carries a visual cue in brackets: what the viewer sees while hearing it. A line with no picture gets cut or merged.
- One witty character maximum; everyone else speaks plainly and differently from each other.
- Leave one thread imperfectly closed. A perfectly tied ending feels manufactured.
- Read the whole script aloud. Any sentence you would not say to a friend gets rewritten. Check dialect words and pronunciation traps and mark them with diacritics before recording.

## 4. Voice first, picture second
- Record or generate the full narration before building scenes. The voice track is the master clock; scenes are cut to it, never the reverse.
- Keep one approved signature voice per project. Log its settings: speed, pitch, dialect notes, and the exact spelling tricks used for hard words.
- Split the narration into numbered segments with start/end times. This segment map is the contract every scene is built against.
- Generated scene audio is never approved audio. Strip it; the master narration is the only voice in the final mix.

## 5. Character and style lock
- One recurring hero with an identity card: 5–8 invariant traits, one locked description paragraph pasted verbatim into every prompt or drawing spec, one default outfit with exact colors.
- Build a reference sheet before scene one: front, three-quarter, side, full body, three expressions. Any character who appears twice gets a sheet first.
- Style lock line: one fixed sentence for rendering style, lighting, and palette, reused unchanged. Add the negative lock: what the style must never become (for example, photorealistic humans when the hero is a cartoon figure).
- Position lock for two-character scenes: state where each character stands or sits for the whole clip and forbid role or position swaps explicitly. Swapped roles are the most common multi-character failure.
- Backgrounds and crowds may be richer than the hero; characters connected to the hero match the hero's style.

## 6. Timed storyboard
- One row per narration segment: segment number, time in–out, line summary, visual, characters present, production method (code / AI clip / still with camera move), and reference files needed.
- No segment longer than about 15 seconds without a visual change; split it.
- Mark the three hardest scenes. Produce those first as a test batch; fix the lock before spending on the rest.

## 7. Scene production — choose the method per scene
**Code-drawn (SVG / Canvas / HTML animation rendered to video):**
- Best for: gauges, counters, diagrams, maps, simple character acting, repeated locations, anything with numbers or text that must be exact.
- Draw the hero once as reusable parts (head, body, arms, expressions) and pose the parts per scene. Identity drift becomes impossible.
- Text, numbers, and logos are rendered by code, so they are always correct. Never ask a video model for readable text.
- Re-renders are free; iterate until timing matches the narration segment exactly.

**AI video clips:**
- Best for: cinematic establishing shots, complex motion, weather, crowds, emotional close-ups.
- Attach the approved references every time; never generate a recurring character from text alone. If a platform refuses the references, stop and switch method instead of proceeding.
- One action per clip, short clips, exact start and end states, camera stated, physics stated (what touches what, what stays still).
- Review every clip frame by frame before it enters the timeline: identity, hands, physics, position swaps, style drift, stray text.

**Still image with camera move:**
- Best for: quiet beats, endings, and covering a failed generation. A slow push-in on a strong still beats a broken clip.

## 8. Assembly
- Lay the master narration first. Place scenes against the segment map; trim scene tails, never narration words. Check every join for complete words.
- Music under narration at a level that never competes; duck it at emotional lines. Confirm music rights before publishing.
- Overlays, counters, and captions are added in the edit, in a font you control — not generated inside scenes.
- Export a light preview first and watch it whole, with sound, before the final render. Check the first second, the hook sync, repeated phrases, and the tail.

## 9. Thumbnail, description, Shorts
- Build the thumbnail from the strongest consequence scene, not the prettiest frame. One face, one object, maximum contrast.
- Description: two lines of premise, chapters if long, and an honest AI-use disclosure line where the platform expects one.
- Cut 2–3 vertical Shorts from the strongest consequences; each Short must stand alone with its own hook in the first two seconds and point back to the full video.

## 10. File discipline
Keep one project folder per video:
- `script.md` — final script with visual cues
- `narration.mp3` + `segments.json` — master voice and its time map
- `characters/` — identity cards and reference sheets
- `storyboard.md` — the timed scene table
- `scenes/` — numbered scene files matching segment numbers
- `final/` — preview and final renders, thumbnail, description

Number everything by segment. A scene file whose number does not match a narration segment does not enter the timeline.

## 11. Acceptance gates (in order)
1. Packaging gate: title + thumbnail sketch approved before scripting.
2. Script gate: read aloud, word count matches target duration, repeated scenes banned.
3. Voice gate: pronunciation checked word by word; dialect traps marked and re-recorded.
4. Test-batch gate: three hardest scenes pass identity and physics review.
5. Assembly gate: full preview watched with sound; joins, sync, and tail verified.
6. Publish gate: thumbnail readable at phone size, description and disclosure in place, Shorts cut.

Never skip a gate to save time; a flaw caught at gate 2 costs minutes, at gate 5 it costs a re-render.

## Honest limits
- Code-drawn animation is controllable and free to re-render, but it will not match cinematic AI footage for realism or emotion. Mixing both in one video needs a deliberate style rule, or the seams show.
- A skill file cannot install itself into a video platform. It works by shaping prompts, specs, and checks; the model still guesses every frame.
- No pipeline guarantees views. Packaging and premise decide most of the outcome; this skill removes production waste, not market risk.
- Do not copy another creator's character, exact look, script, or thumbnail. Study the format's mechanics — premise, pacing, recurring character — and build an original character and stories on top. Imitating a protected character design can trigger copyright and reused-content problems even when every frame is self-made.
- Free tiers change without notice. Verify credits, resolution, and watermark terms on the day of production, and keep a fallback method per scene.
