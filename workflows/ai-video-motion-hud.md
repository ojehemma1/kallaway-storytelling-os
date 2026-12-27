# AI Video + Motion HUD Workflow

A practical, budget-conscious workflow for documentary-style short-form videos, product explainers, bounty ads, and founder-led content. The goal is to use available project assets intelligently, make the edit feel intentional, and keep the story and evidence clear.

> Tool interfaces and free-tier limits change. Verify current availability, export limits, watermark rules, commercial-use terms, and regional access before production. A $0 workflow means no required paid subscription; it does not guarantee every tool or feature will remain free.

## 1. Production principles

### The 70/30 asset rule

Aim for:
- **70% real or project-owned source assets:** product screen recordings, screenshots, founder footage, approved logos, existing brand visuals, actual product footage, diagrams, documents, and verifiable proof.
- **30% generated or stock-style supporting visuals:** atmosphere, abstract transitions, illustrative scenes, backgrounds, and non-evidentiary cutaways.

This is a planning target, not a rigid quota. If the project has strong real footage, use more. If the subject is abstract, generated imagery may carry more of the visual load. Never use generated imagery as if it were proof of a real event, customer, product result, or transaction.

### Asset hierarchy

1. Actual product capture or approved project footage.
2. Original diagrams, charts, and screen recordings.
3. Licensed stock or public-domain material with verified rights.
4. Generated supporting visuals.
5. Generic filler footage only when it adds real context.

Keep an asset log with filename, source, permission, intended use, and any required attribution.

## 2. $0-oriented production pipeline

### Phase A: Pre-production

1. Lock the story angle using `SKILL.md`.
2. Write the voiceover before generating visuals.
3. Split the script into 2–4-second visual beats where practical.
4. Build a shot list: what the audience should see, what the shot proves, and where the asset comes from.
5. Collect real assets before generating anything.
6. Create a simple storyboard or contact sheet to check visual variety.
7. Confirm the platform, duration, aspect ratio, frame rate, safe zones, and export requirements.

### Phase B: Voice

- Use a voice the user owns or has permission to use.
- A free text-to-speech service may be used only after checking its current commercial-use terms, attribution requirements, and export restrictions.
- Do not clone a real person's voice without explicit authorization.
- Do not imply an AI-generated voice is a real founder, customer, or public figure.
- If the user does not want to record their own voice, use a properly licensed synthetic voice or text-led edit.
- Generate in short paragraphs or sentence groups to make corrections easier.
- Keep pronunciation notes for names, acronyms, token tickers, and technical terms.

### Phase C: Visual generation and assembly

A suggested target configuration when the selected tool supports it:
- **Model/workflow:** Veo 3.1 Lite or another currently available free/low-cost generation option.
- **Frame:** vertical 9:16 for TikTok, Reels, and vertical X placements.
- **Motion source:** use generated clips for supporting scenes; use real captures for product claims.
- **Animation:** target 60fps only when the source, editor, and export path genuinely support it. Do not assume frame interpolation creates real detail.
- **Shot length:** create clips long enough to provide edit handles, then trim to the story beat.
- **Consistency:** keep a reference sheet for character, wardrobe, lighting, location, and colour treatment when recurring generated subjects are necessary.

Veo 3.1 Lite availability, naming, pricing, resolution, aspect ratio, frame rate, and commercial terms can change. Verify them in the product interface before relying on a particular setting. Do not claim a tool is free or watermark-free without checking.

### Phase D: Edit and finish

1. Assemble voiceover first.
2. Build the story rhythm around the voice, not around random transitions.
3. Place real product evidence at the exact line it supports.
4. Add HUD or typography only when it clarifies the story.
5. Mix voice, music, ambience, and effects.
6. Add captions and check them on a phone-sized preview.
7. Export, review the export itself, and correct any defects.

## 3. Motion HUD system

A HUD (heads-up display) is an information overlay. It should help the viewer understand a system, metric, process, location, or decision. It should not exist merely to make a video look technical.

### HUD components

Use a small visual language consistently:
- **Primary label:** the name of the current subject or system.
- **Secondary label:** a short explanatory phrase.
- **Data callout:** one number or fact with a clear unit and source.
- **Progress indicator:** only when it represents real progress or a deliberate narrative sequence.
- **Connector line / target reticle:** only when it points to something meaningful.
- **Timestamp or status:** only when accurate and relevant.
- **Source marker:** where the audience may need to verify a figure.

### Visual hierarchy

- One primary focal element per frame.
- One dominant data callout at a time.
- Use a consistent type scale and spacing system.
- Keep contrast high enough for mobile viewing.
- Avoid tiny labels, dense fake dashboards, meaningless coordinates, and decorative unreadable code.
- Do not imitate a real trading terminal or security dashboard in a way that could mislead viewers about live data.

### Safe zones for 9:16

Treat the exact interface overlays as platform-dependent and verify using a current platform preview. As a conservative starting point:
- Keep essential text and logos away from the extreme top and bottom.
- Leave room on the right for platform interaction controls.
- Keep subtitles above the bottom caption/description and control area.
- Keep the key subject near the centre-left or centre where possible.
- Preview on an actual phone and on the target platform before publishing.

Do not rely on a single universal pixel-safe-zone value. UI overlays vary by platform, device, placement, and app version.

### Caption placement

- Use one or two lines at a time.
- Keep captions inside the central safe area.
- Avoid covering faces, product controls, charts, or the evidence being discussed.
- Break lines at natural speech boundaries.
- Highlight only key words; do not animate every word if it reduces readability.
- Use a readable font, strong contrast, and a subtle background or outline when necessary.
- Check the smallest phone preview, not just the editing monitor.

### Motion timing and easing

Use motion to direct attention:
- **Fast accent:** roughly 150–250ms for a small highlight, tick, or short transition.
- **Standard reveal:** roughly 250–450ms for a label, panel, or callout.
- **Deliberate reveal:** roughly 450–700ms for a major data panel or scene transition.
- **Hold:** long enough for the viewer to read and understand the information.

Suggested easing:
- Ease-out for elements entering and settling.
- Ease-in for exits.
- Ease-in-out for movement between two positions.
- Avoid spring or bounce motion on serious data unless the brand tone supports it.

These are starting ranges, not mandatory laws. Adjust to the voiceover, screen complexity, and platform. A 200ms effect is not useful if the viewer cannot read the result.

### 2–4-second visual logic

A new visual beat every 2–4 seconds can help short-form pacing. A “new visual” may be a crop, highlight, screen zoom, diagram change, text reveal, or cut to a new shot. It does not require a new generated clip every few seconds.

Every change must do at least one job:
- Add information.
- Prove a claim.
- Clarify a process.
- Increase or release tension.
- Shift the audience's perspective.

## 4. Four-layer audio mix

Treat these as starting mix targets, not universal mastering standards. Meter the final export and listen on headphones and a phone speaker.

| Layer | Role | Starting level / target |
|---|---|---|
| 1. Voice | Main information and emotional anchor | Peaks around -6 to -3 dBFS; keep average speech clearly above the bed |
| 2. Music | Mood and pacing | Commonly 18–24 dB below the voice during dialogue; reduce further when the voice is dense |
| 3. Sound effects | Transitions, impacts, interface cues | Often 10–16 dB below the voice; transient peaks should not startle or mask speech |
| 4. Ambience | Space, environment, texture | Often 24–30 dB below the voice; barely noticeable unless the scene needs it |

Use the meter and the ear together. These are relative starting points; source loudness and the platform's loudness normalization will affect the final result.

### Audio ducking

- Lower music under speech by roughly 6–12 dB from its non-dialogue level, then adjust by ear.
- Use a short, smooth attack so the music does not pump abruptly.
- Use a release long enough to avoid audible jumps between phrases.
- Duck effects or ambience if they mask consonants or important detail.
- Do not duck every sound automatically; a deliberate impact may briefly sit above the voice if it remains comfortable and intelligible.
- Keep dialogue intelligible at low phone-speaker volume.
- Check for clipping, harsh sibilance, hum, room noise, and sudden loudness changes.

### Voice cleanup

1. Remove unwanted clicks and handling noise.
2. Reduce persistent background noise conservatively.
3. Use EQ to remove unnecessary rumble and improve intelligibility.
4. Apply compression gently to control inconsistent delivery.
5. De-ess only when sibilance is distracting.
6. Normalize or limit the final signal without crushing dynamics.
7. Listen again after export.

Do not over-process the voice until it sounds metallic or unnatural.

## 5. Recut + Whisper transcript workflow

Use a transcript-led workflow when the source is a long recording, interview, founder explanation, or existing video.

1. Import the source into Recut or another editor that can detect pauses and help remove silence.
2. Generate a transcript with Whisper or another speech-to-text tool.
3. Review the transcript manually. Automated transcription can mishear names, numbers, accents, acronyms, and technical terms.
4. Mark the strongest story moments: tension, proof, surprising detail, explanation, and payoff.
5. Build a paper edit from the transcript before cutting the video.
6. Remove dead air longer than 0.10 seconds only when it is not an intentional pause, breath, or emotional beat.
7. Preserve sentence meaning. Never cut words in a way that changes what the speaker said.
8. Rebuild the edit around the story's causal progression.
9. Add supporting footage and captions after the spoken structure is sound.
10. Compare the final edit with the original recording to ensure context and meaning remain intact.

If the source includes customer statements, legal claims, financial claims, or sensitive information, verify the wording and obtain the required permission before publishing.

## 6. Contact-sheet QA

A contact sheet is a grid of representative frames from the edit. It helps identify repetition, inconsistent style, empty frames, and visual clutter.

### Create the sheet

- Export one frame per major beat or sample at regular intervals.
- Include the opening, each major visual change, the payoff, and the final frame.
- Arrange frames in chronological order.
- Add a timecode or beat label under each frame.
- Keep the sheet large enough to inspect text and composition.

### Review each frame

- Is the subject obvious?
- Does the image support the current line?
- Is the focal point clear?
- Is there enough visual variety?
- Are HUD elements consistent?
- Is any text too small?
- Are captions in the safe area?
- Does the image look generated when it is supposed to be evidence?
- Are there continuity errors in recurring characters or objects?
- Is there any unintended logo, watermark, artifact, or unlicensed asset?

### Sequence review

Look at the sheet as a sequence, not just as individual images:
- Does the story visibly progress?
- Are too many shots visually identical?
- Does the visual peak align with the narrative peak?
- Does the ending feel like a deliberate landing?
- Is the first frame understandable without context?

## 7. Final export checks

- Correct aspect ratio and resolution for the placement.
- Frame rate matches the project and export plan.
- No black frames, frozen frames, missing media, or accidental blank gaps.
- No clipping or abrupt audio changes.
- Captions are accurate and readable.
- Text and logos remain within safe zones.
- Real product screens are legible and current.
- No unsupported metrics or misleading generated scenes.
- Music, footage, fonts, and voice are cleared for the intended use.
- Watch the exported file from beginning to end on a phone before delivery.

## 8. Production handoff

Deliver:
- Final export.
- Editable project file when requested and available.
- Voiceover and transcript.
- Asset/source log.
- Caption file or caption text.
- Contact sheet.
- List of generated or reconstructed visuals.
- Any claims that still need client verification.

A polished video is not complete if its evidence, rights, or factual claims are unclear.
