---
name: "elevenlabs-voice-review"
description: "Use whenever ElevenLabs speech is planned or generated for a video or script: prepare the text and voice, check every line against the script by transcript and by sound, fix clear mistakes, and send doubtful lines to the user first."
---

# ElevenLabs voice review

Prepare the text and voice before generating, then run the steps after every ElevenLabs generation, before the audio goes into an edit or render. Talk to the user in their own language.

## Before generating Arabic speech

1. **Voice.** For fusha, offer only voices labelled Modern Standard Arabic, and state each voice's accent label when the user chooses. An Egyptian-labelled voice tends to turn ق into a hamza. Audition with a real line that has several ق.
2. **Full tashkeel.** Vocalize every word of the script correctly and get the user's approval of the text before spending credits. A word before a pause ends in sukun.
3. **Names.** Agree with the user on how each foreign name sounds. For a French sound, write the name in Latin letters inside the Arabic text (`Arsène Lupin`). Subtitles keep the Arabic spelling.
4. **Cost.** Estimate the credits (measured on eleven_v4: 0.5 per character, tags and diacritics included) and say so if the real cost goes over.

## Steps

1. **One file per line.** Keep each script line in its own audio file, named by its line ID, so a fix regenerates that line only.
2. **Transcribe.** Run Whisper on every file with the language set (for Arabic, `ar`) and the largest model that runs in reasonable time. Do not give Whisper the script as a prompt, because it can then write the expected words instead of what was said.
3. **Compare.** Before comparing, strip audio tags such as [whispering], diacritics and punctuation, and unify letter forms (أ/إ/آ to ا, ى to ي, ة to ه). Compare word by word with the script.
4. **Check the audio itself.** Flag a file that is silent, cut off, far too long or short for its text, or that reads a tag aloud. Whisper corrects what it hears, so also run a phoneme model (`facebook/wav2vec2-lv-60-espeak-cv-ft`) and check every ق, every foreign name, every shadda, and the short vowels of three-vowel verbs (قَبَضَ، نَظَرَتْ، وُجِدَ). When a short vowel is in doubt, measure the vowel itself (F1 and length): the phoneme model has passed a wrong one. After a French name the model gets confused, so cut out the Arabic part and check it alone.
5. **Sort each mismatch:**
   - **Clear mistake:** a missing, added, repeated or changed word, a tag read aloud, or a cut-off ending. Fix it without asking.
   - **Doubtful:** names, foreign words, diacritics and case endings, or a word that Whisper may have misheard. Transcribe it again with another Whisper model or setting. If it is still unclear, do not regenerate it. Send it to the user first.
6. **Fix.** Regenerate only the wrong line, with the same voice, model and settings. Add diacritics or respell the problem word phonetically in the text sent to ElevenLabs only. Subtitles keep the original spelling. Tricks that have worked:
   - A weak word at the start of a line: say it twice (`قَبَضَ. قَبَضَ الْقُبْطَانُ`) or put a short lead-in before it, then cut at the pause and keep the good one.
   - One wrong word in a good line: splice in a good take of that part instead of regenerating the whole line, then listen for a jump at the join.
   - A short vowel that sounds like sukun: lengthen it slightly.
   - Compare the new take with the old one before replacing it. Full tashkeel does not make every take better.
7. **Check again.** Transcribe the new file. After two failed attempts on one line, stop and send it to the user, so credits are not wasted.
8. **Update timing.** If a line's length changed, update the timeline and subtitles.

## What to send the user

- For each doubtful line: the audio file, the script text, what Whisper heard, and the word in question.
- Every remaining mismatch, however small, with its minute in the film.
- The whole audio on its own, for approval before any picture or render.
- A short summary: how many lines were checked, which were fixed and why, which need their ear, and the credits spent on fixes.

## Limits to state honestly

Whisper returns text. It catches wrong or missing words, but it often misses wrong diacritics, stress, accent and tone. The phoneme model misses some short vowels too. Never say that the pronunciation is confirmed correct because the checks pass; the user's ear decides. Recommend that the user listens once to the full audio before the final render.

## Do not

- Regenerate a line only because Whisper spelled a name differently.
- Change the script's wording to get around a pronunciation problem without asking.
- Overwrite an approved file before its replacement passes the check. Keep the old version until then.
