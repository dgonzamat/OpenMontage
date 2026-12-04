# OpenMontage

**MANDATORY: Read [`AGENT_GUIDE.md`](AGENT_GUIDE.md) before responding to ANY user message.**

Do not act on the user's request until you have read AGENT_GUIDE.md.
It contains routing rules that determine your first action based on what the user asked.
Skipping it WILL cause you to take the wrong action.

There are no instructions in this file. All instructions are in AGENT_GUIDE.md.

## User preferences (standing)

- **Use the most advanced capability OpenMontage has that needs no API keys.** The user has no API keys. Do not ask for keys or propose paid providers as the main path. Mention key-based options in one line at most.
  - Animation: HyperFrames + GSAP plugins (DrawSVG, MorphSVG, SplitText, MotionPath), Three.js (`threejs_world`) for 3D/volumetric shots, and SVG character rigs. Do not settle for basic tweens when these fit the brief.
  - Voice: local Piper TTS (`en_US-ryan-high` for English documentary narration).
  - Re-check the registry each session: if a stronger key-free or local option appears, use it.
