# Creative Toolchain Integration

This repository remains the storytelling brain. It is not a video-rendering application yet: the current root has no `package.json` or Remotion app. Keep rendering dependencies inside a dedicated production workspace instead of adding a large toolchain to the storytelling repo.

## Recommended installs

Run these commands from the repository root in a terminal where Node.js and the selected coding agent are available. They install agent skills into the local agent environment/project; they do not install apps into ChatGPT or Google AI Studio itself.

### Core video and motion

```bash
# Official Remotion agent skills
npx skills add remotion-dev/skills

# GSAP agent skills
npx skills add https://github.com/greensock/gsap-skills

# iArt motion-graphics skills (choose relevant skills when prompted)
npx skills add iart-ai/motion-skills

# Taste Skill: design and frontend direction
npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend
```

### Additional specialist skills

```bash
# High-craft motion direction (early release)
npx skills add Tejashmakwana/motionmaxxing

# Marketing strategy and conversion skills
npx skills add coreyhaines31/marketingskills

# UI/UX design intelligence
npx skills add nextlevelbuilder/ui-ux-pro-max-skill
```

### Recut

Recut is a full editing toolkit, not just a prompt file. Its documented Claude Code install is:

```bash
git clone https://github.com/Romeoonchain/recut.git ~/.claude/skills/recut
```

It needs FFmpeg/ffprobe and Python packages including NumPy, Pillow, OpenCV, faster-whisper and Playwright/Chromium for the relevant workflows. Install only the parts needed. For Google AI Studio or another agent, point the agent to the repository's `SKILL.md`, scripts, references and examples; copying only `SKILL.md` will not provide the editing scripts. Keep `recut-library/` in persistent storage and outside public repos if it contains private references.

### Teardown

Teardown is a specialist 3D machine-simulator skill, not a general video editor. Its documented install is for Claude Code:

```bash
npx skills add elvarofficial/teardown -g -a claude-code
```

Requirements listed by its README: Node 20+, npm install, Playwright Chromium, FFmpeg for video capture and Python for sound. Use it only for mechanical/technical explainers where an interactive teardown adds value.

## Separate application: VoiceStudio

[VoiceStudio](https://github.com/debpalash/VoiceStudio) is a standalone AI voice application, not a library to add to this repository. Its repository declares **AGPL-3.0-only**. Review that license and its model/engine terms before redistributing or incorporating code. It may require substantial local compute and model downloads; do not promise it will run well on a phone or low-spec machine. For narration, check the current release, platform support, model requirements and commercial-use terms before choosing it. Keep voice samples and generated private audio out of Git.

## Reference-only resources

- [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15): a reference gallery with prompts and source examples, not a runtime or installable editor. Use it to study broad visual approaches; do not copy the films or their assets wholesale.
- [Motion Video Director / Motion-graphics-skill](https://github.com/mattypark/Motion-graphics-skill): the supplied repository's README identifies a separate canonical author/repository for its installer and includes an all-rights-reserved notice. Treat the link as a reference only; do not copy its skill/source into this MIT repo without confirming the actual upstream license and provenance.

## What belongs where

| Component | Where it belongs | Why |
|---|---|---|
| Kallaway Storytelling OS | Repository root | Story and editorial decision system |
| Creative Production Orchestrator | `.agents/skills/creative-production/SKILL.md` | Routes tasks to the right specialist |
| Remotion + React packages | A dedicated `production/<project>/` app | Rendering runtime and app dependencies |
| GSAP | A dedicated web/animation app | DOM/Canvas animation dependency |
| Recut scripts, styles, references | Full Recut skill install or separate workspace | SKILL.md alone is not enough |
| VoiceStudio | Separate local application | Large independent app with its own license |
| Motion style galleries | Documentation/reference links | Inspiration, not dependencies |

## Safety and maintenance

- Pin versions in the actual production app after verifying compatibility.
- Review dependency licenses and security advisories before installation.
- Never commit API keys, voice samples, client footage, private reference videos or generated secrets.
- Do not install every dependency at once. Select the engine per project.
- Recheck current install instructions and terms before each new setup; upstream projects can change.
