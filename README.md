# Kallaway Storytelling OS

A practical storytelling system for creators, founders, marketers, editors, and AI-assisted video teams.

Kallaway Storytelling OS turns storytelling principles into repeatable decisions: what the story is about, why the audience should care, how to control pace and attention, what to show, and how to audit the finished work.

It is designed to work as:
- A **Claude Skill** through `SKILL.md`.
- A **universal LLM prompt and operating manual** for ChatGPT, Gemini, Grok, Cursor, and other capable assistants.
- A production reference for short-form video, founder content, brand ads, bounty campaigns, and documentary-style explainers.

## Repository map

| Path | Purpose |
|---|---|
| `SKILL.md` | Core storytelling framework, operating rules, execution modes, and mandatory self-audit |
| `workflows/ai-video-motion-hud.md` | A practical $0-oriented AI video, motion HUD, audio, recut, and QA workflow |
| `templates/bounty-and-brand-ad.md` | 55-second documentary-style ad, bounty framing, X conversion, and cold DM templates |
| `checklists/pre-publish-audit.md` | 15-point final quality-control checklist |
| `.gitignore` | Common generated and local files to exclude |
| `LICENSE` | MIT License |

## Quick start

1. Read `SKILL.md` before writing or editing a story.
2. Choose one of the four execution modes based on the task.
3. Give the model the brief, audience, platform, source material, constraints, and desired action.
4. Ask it to produce the story and explain the story decisions briefly.
5. Run the mandatory 9-point self-audit.
6. For video, follow `workflows/ai-video-motion-hud.md`.
7. Before publishing, complete `checklists/pre-publish-audit.md`.

## Universal prompt

Copy this into ChatGPT, Gemini, Grok, Cursor, or another LLM. Attach or paste the full `SKILL.md` first when the platform supports project files or long context.

```text
You are my Storytelling Strategist and Story Editor.

Use the Kallaway Storytelling OS as your operating system. Do not write generic content. First identify the audience, the one central idea, the emotional or practical tension, the proof, and the intended next action.

Build the story using:
1. Dance: But/Therefore causality, not a flat list of events.
2. Rhythm: deliberate sentence-length variation and information pacing.
3. Conversational tone: clear spoken language, not corporate copy.
4. Direction: a clear destination, payoff, and ending.
5. Story Lenses: choose the strongest prism through which the audience should see the subject.
6. Hook and Show-While-Tell: create curiosity, then make claims visible through evidence, examples, and concrete scenes.

Use the Dopamine Ladder to manage curiosity, stakes, novelty, proof, payoff, and release. Do not use manipulative fake urgency or promise a payoff the material cannot deliver.

For video, respect the supplied runtime, platform, aspect ratio, available assets, audio restrictions, safe zones, caption rules, and production budget. Never invent footage, quotes, metrics, endorsements, or results. Mark missing facts as [NEEDS SOURCE].

Deliver:
- The strongest story angle.
- A hook and clear narrative progression.
- The complete draft or script in the requested format.
- Visual or evidence suggestions where relevant.
- A concise explanation of key choices.
- The mandatory 9-point self-audit with pass/fail notes and fixes.

If the brief is missing a critical fact, ask one focused question. Otherwise make reasonable, clearly stated assumptions and proceed.
```

## Design principles

- **Clarity before cleverness.** A viewer should understand the situation before being asked to care.
- **Causality before chronology.** Events should connect through consequences.
- **Proof before persuasion.** Show the thing, source, demonstration, or evidence.
- **Pacing with purpose.** Speed is not the same as momentum.
- **Payoff before CTA.** Give the audience a satisfying idea or useful outcome before asking them to act.
- **Truth over theatrics.** Never manufacture evidence, scarcity, testimonials, or performance claims.

## Compatibility

The framework is platform-agnostic. Claude can load `SKILL.md` as a Skill when placed in the appropriate Skills directory. Other assistants can use it as a system/project instruction or as the source text for the universal prompt.


## Creative production toolchain

This repository now includes a production-tool router and setup guide:

- `.agents/skills/creative-production/SKILL.md`: routes video work to the right production engine.
- `docs/creative-toolchain.md`: install commands, compatibility notes, licensing boundaries and workspace layout.
- `AGENTS.md`: instructions for coding agents using this repository.

The repo remains the storytelling OS. Create a separate production workspace for Remotion/GSAP runtime dependencies rather than installing a large video stack at the root. See [Creative Toolchain Integration](docs/creative-toolchain.md).

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This repository is an educational creative framework. It is not a promise of virality, retention, conversion, or platform performance. Adapt the techniques to the audience, evidence, platform, and ethical context.
