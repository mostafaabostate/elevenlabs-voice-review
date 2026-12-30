# elevenlabs-voice-review

A Claude skill that prepares and reviews ElevenLabs speech for videos and scripts, with extra care for Arabic.

It helps with the voice, tashkeel and names before you generate. Then it checks every line against the script by transcript and by sound, fixes clear mistakes, and sends you the doubtful lines to decide.

## Install

- **Claude Code:** put `SKILL.md` in `~/.claude/skills/elevenlabs-voice-review/`.
- **Claude app:** add a zip of a folder named `elevenlabs-voice-review` that holds `SKILL.md`, where the app's settings let you upload a skill.

## What it needs

- Access to ElevenLabs. Generating and fixing lines spends your credits.
- Whisper, to transcribe the audio.
- The phoneme model `facebook/wav2vec2-lv-60-espeak-cv-ft`, to check the sounds.

## Limits

Automatic checks miss some wrong vowels, stress and accent. Listen to the full audio before you publish it.
