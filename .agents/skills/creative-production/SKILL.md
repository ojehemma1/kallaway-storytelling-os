---
name: creative-production-orchestrator
description: Orchestrate research-backed, story-first short-form video and motion-graphics production using the Kallaway Storytelling OS, Remotion, GSAP, Recut, motion-skills, Motionmaxxing and the optional audio tools. Use when planning, scripting, storyboarding, animating, editing, captioning, sound-designing, rendering or QA-checking a video.
---

# Creative Production Orchestrator

Use this skill as the production router for this repository. Read the root `SKILL.md` first. It owns story decisions. This skill owns production decisions and tool selection.

## Non-negotiable rules

- Preserve the Kallaway story logic: one audience, one central idea, real tension, evidence, payoff.
- Never invent product capabilities, metrics, quotes, testimonials, footage, transactions or performance results.
- Use real project-owned assets for product claims. Clearly label illustrative, generated or simulated visuals.
- Respect source licenses. Do not copy reference videos, music, logos, voices or distinctive creative expression. Learn general craft, not protected content.
- Do not add paid APIs or paid generation without explicit approval. Prefer local rendering and no-key workflows.
- The user does not want to record their own voice for client videos. Offer licensed synthetic narration or text-led editing; do not assume a voice clone is authorized.
- Keep all API keys, private footage, voice samples and client assets out of Git.
- Generate storyboard/contact-sheet stills and review them before expensive full renders, unless the user explicitly asks to skip approval.
- Inspect the actual rendered export. Never claim QA passed without running the checks.

## Choose the production engine

| Need | Preferred route | Notes |
|---|---|---|
| Programmatic video, editable timeline, repeatable MP4 | Remotion | React-based compositions; use official Remotion Agent Skills. |
| Web/DOM animation, timelines, scroll interactions | GSAP | Use GSAP skills and install `gsap` only inside an actual app workspace. |
| Learn an edit style, transcript-led recut, captions, stems, sound cues | Recut | Full skill repo includes scripts, references, styles and assets; SKILL.md alone is incomplete. |
| High-craft brand film / kinetic typography / product promo | Motionmaxxing | Early-release skill; inspect its gates and known limitations. |
| Broad motion-graphics skills and explainer recipes | iArt Motion Skills | Agent Skills collection; choose only the relevant sub-skill. Some online generation/MCP features require paid plans or API keys. |
| UI mockups, interface animation, landing-page visual direction | Taste Skill + UI UX Pro Max | Use for real product UI and web assets, not as a replacement for video rendering. |
| 3D mechanical/technical explainer | Teardown | Specialized interactive simulator; separate from ordinary motion-graphics editing. |
| Marketing strategy and distribution | Marketing Skills | Use for positioning, hooks, CTA, landing-page and campaign support. |
| Narration / dubbing / TTS | VoiceStudio or another approved TTS provider | VoiceStudio is a separate AGPL-3.0 app, not a dependency of this repo. Check hardware, model and license requirements first. |

## Default production pipeline

1. **Brief:** identify audience, platform, runtime, aspect ratio, desired action, available assets, budget and rights.
2. **Story:** use root `SKILL.md` to define the angle, hook, BUT/THEREFORE beats and payoff.
3. **Script:** write natural spoken narration first. Mark unverifiable claims `[NEEDS SOURCE]`.
4. **Evidence map:** map every factual claim to a real screenshot, screen recording, document or source. Never use generated visuals as proof.
5. **Storyboard:** make a beat-by-beat shot list with timing, visual, movement, text, source asset and audio cue.
6. **Voice:** use user-approved, properly licensed synthetic voice or text-led edit. Review names, acronyms, token tickers and pronunciation.
7. **Build:** choose Remotion for timeline/video, GSAP for web animation, Recut for reference-led editing, or Motionmaxxing for high-craft brand films. Avoid mixing engines without a reason.
8. **Audio:** balance voice, music, effects and ambience; use only owned/licensed audio. Check clipping and intelligibility.
9. **Captions:** verify transcript, timing, line breaks, safe zones and mobile readability.
10. **QA:** inspect contact sheets and the final export for factual accuracy, black/frozen frames, missing media, audio peaks, captions, aspect ratio and rights.
11. **Delivery:** export MP4 plus requested source project, captions/transcript, asset log and unresolved fact checks.

## Recommended default for this repo

This repository is a storytelling OS, not yet a Remotion app. Do not add framework dependencies at the repository root. When a video project is commissioned, create a separate `production/<project-name>/` workspace or a dedicated Remotion app, then install the selected runtime there.

For an ordinary Web3 launch/explainer:
- Kallaway OS for story and script.
- Recut for reference analysis and paper edit when source footage exists.
- Remotion for final composed video and reusable scenes.
- GSAP only for web/DOM motion that benefits from its timeline API.
- iArt motion skills or Motionmaxxing for specialist design direction.
- VoiceStudio/TTS only after checking local hardware, voice rights and licensing.

## Prompt starter

"Use the Creative Production Orchestrator and Kallaway Storytelling OS. First inspect the supplied project assets and facts. Build one clear story with a specific hook and payoff. Produce a script, evidence map, timed storyboard, voiceover direction, motion plan, sound cue sheet and QA checklist. Use the lightest compatible local tools. Do not invent claims or assets. Show the storyboard before rendering the final video."
