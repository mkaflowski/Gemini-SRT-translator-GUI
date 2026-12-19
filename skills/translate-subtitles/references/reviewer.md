# Reviewing the translation

Read this before the review. It is also the whole brief for a reviewer subagent: together with the paths (`$S` scripts, `$W` work folder, the glossary, `<output.srt>`, the video) and the batch numbers, it is all the subagent needs.

Review like a senior subtitle editor, **reading dialogue sequences in context**, never as a regex or CPS pass. Read the glossary first (`<folder>/.translate_work/glossary.md`): the film, the characters and their gender, `ty`/`pan`, the settled terms and recurring lines.

## Input: `review_NNN.json`

Each item has:
- `index`: the cue number in `<output.srt>`, used by the fixes,
- `original`: all overlapping source cues, with `{xx: ...}` reference lines and `{sdh: SPEAKER (NOTE)}` taken from the English SDH track or file: use it to verify who speaks (`FATIHA:` vs `LATIF:`),
- `translation`,
- `cps` (only when over 17 characters per second),
- `repeated_at` (only when the same source line recurs elsewhere in the film, with the translation used there).

For a doubt about who speaks, gender, formality or scene intent left after that, check the saved **screenplay / synopsis** in `<folder>/.translate_work/` (if listed in `glossary.md`) first, **listen to the audio clip** for the speaker's gender/voice (`python "$S/subs_tool.py" audio "<output.srt>" "<video>" --index 214 --out-dir "$W/audio"`), or **look at the video** for the listener's gender or on-screen text (`python "$S/subs_tool.py" frames "<output.srt>" "<video>" --index 214 --out-dir "$W/frames"`).

## What is a defect

Report only **real** defects:

- `translation`: wrong meaning, lost information, wrong name/number/unit
- `coherence`: an answer that doesn't fit the question, a lost echo or callback between speakers
- `hallucination`: content not in the original
- `spelling`: spelling, grammar, punctuation, typos
- `unnatural`: correct but not what a Pole would say (calque, word order, register). **A calque is a defect even when it is grammatical and the meaning comes through**: if a Polish speaker would never say it that way (*"Świat wierzy w pewną rzeczywistość o mnie"*, *"Robiłam źle to, że"*, *"moja niepewność"* for *insecurity*, *"Wybierz kawałek mądrze"*), report it with the natural wording. "An acceptable alternative" means another natural Polish wording, never a literal one
- `gender`: wrong gender, number or formality of the speaker or the listener
- `condense`: too long to read (`cps`) where a shorter wording keeps the meaning, or a word-for-word rendering of something a subtitler would say in a few words. Meaning has priority: never condense so far that the sentence loses its sense; a cue slightly over the reading speed is better than a cut one

Condensing and dropping filler are **not** defects; dropping information the story needs **is**. An acceptable alternative is not a defect. Don't invent defects.

**Read across cues.** The defects left most often are visible only there:
- an answer that doesn't fit the question (*"Nie kucharzem. Pisarzem."* after *"Młody mówi, że gotuje"* → the question must say *"jest kucharzem"*),
- a running joke or mispronounced word that must stay the same each time (*"building's Roman"*; don't "fix" it the first time),
- callbacks and bookend quotes between distant scenes (`repeated_at`: e.g. a parable or proverb read at the beginning and at the end of the film must use the same Polish wording),
- consistent family terms, nicknames and proper names from the first batch to the last (e.g. if *"Baba"* is translated as *"tato"*, never switch to raw *"Baba"* / *"babę"* / *"baba"* in later batches; keep one spelling and Polish declension for names like *Khadija* → *Khadiji*, *z Khadiją*; never confuse a character's name like *Fatiha* with a religious term like *Al-Fatiha*): the glossary says which form was chosen,
- tense and person (*"I think I got it"* → *"chyba je dostałem"*, not *"dostanę"*),
- agreement across a line break (*"na kałamarnice, od którego"* → *"na gulasz z kałamarnicy, od którego"*),
- `pan`/`ty` changing inside one conversation for no reason,
- signs and letters written the Polish way (*"To whom it may concern"* → *"Szanowni Państwo,"*),
- a sentence split over 2–4 cues: read it whole; a cue ending on a construction copied from the English break (*"- Robiłam źle to, że"* for *"What I was doing wrong is"*) is a defect: rebuild the Polish sentence over the same cues,
- register by voice: news anchors, quoted articles and court rulings in neutral written Polish, not *"odsiadka"*, *"ma zarzuty"*, *"kłamczucha"* (the glossary's "Registers by source"),
- titles of films, series and books (including the film's own opening/closing title card): the official Polish title from the glossary (`Polish title` / "Titles and real-world references"), or the original title when none exists; a made-up, literal or borrowed Polish title is a `translation` defect,
- leaked unbracketed SDH descriptions and language/speaker labels (common in French tracks: `Po japońsku:`, `Po angielsku:`, `- Mari:\n- ...`, `Mari pisze na tablicy.`, `Jedno puknięcie.`): strip labels from spoken cues and delete standalone sound/action descriptions with `{"index": "...", "delete": true}` unless the user asked to keep SDH,
- amounts written the Polish way (*"60 mld dolarów"*, not *"60 mld $"*); technical terms rendered by meaning (*"patient testing"* → *"badania krwi pacjentów"*, not *"badania na pacjentach"*).

**Polish naturalness**, typical calques (read the Polish dialogue aloud on its own, without leaning on the source syntax — do not stop looking for subtle calques just because you already fixed mechanical/SDH issues in the same batch, and when reviewing existing Polish subtitles don't gloss over short lines that look grammatical in isolation):
- From English: *"Przysięgam"* for a casual *"I swear"* (→ *"Serio"*, *"Mówię ci"*), *"Ta, ta, ta"* (→ *"Tak, tak"*), raw anglicisms like *"Wow."* / *"O, wow."* (→ *"O rany."*, *"No proszę."*, *"Nieźle."*, *"Niesamowite."*), bare *"O."* from English *"Oh."* (either delete the cue / drop the `- O.` line when the viewer hears it and it adds nothing, or use *"Aha."* / *"O!"* when realization/surprise matters), stiff words in casual speech (*"wadzi"*), *"Start o 11:00"* (→ *"Zaczynamy o 11:00"*), a swear word without commas (→ *"Kurwa, ideał."*), an object English left implied (*"Rzucam to"* → *"Rzucam studia"*), short elliptical *"It's (not) ..."* replies (*"Ten plan?" - "To nie mój."* → *"Nie jest mój."* / *"To nie mój plan."*), food names word for word (*"basy pasiaste"* → *"bassy"*), and bare 1–2 word follow-up questions (*"I need a photo." - "Of what?"* → *"Zdjęcie czego?"*, not *"Czego?"*; *"Like what?"* → *"Na przykład?"*; *"For what?"* → *"Po co?"*).
- From French (and other Romance sources): *"Pourquoi + infinitive"* copied as *"Po co chcieć więcej..."* (→ *"Czego chcieć więcej..."*), *"faire sa toilette"* as *"toaleta"* (→ *"mycie"* / *"umyć się"*), stiff participles like *"en vous laissant dormir"* → *"zostawiając pana śpiącego"* (→ *"gdy pan śpi"* / *"dając panu pospać"*), literal *"voir arriver le café"* → *"gdy przychodzi kawa"* (→ *"widok kawy"*), or *"il y a de quoi"* → *"Jest o co."* (→ *"Nic dziwnego."*).

## Output

**Fixes.** A JSON list, one item per corrected cue, with the **whole** corrected subtitle:

```json
[{"index": "12", "text": "the whole corrected subtitle (with \n)", "category": "gender", "problem": "..."},
 {"index": "116", "delete": true, "category": "spelling", "problem": "only a hesitation sound"}]
```

Follow the format rules of the translation: at most 2 lines of ≤ 42 characters, `- ` for each of two speakers, plain `-` (never `—`/`–`), `„...”` quotes, tags kept, no `{xx: ...}` lines.

The main reviewer writes `$W/fixes.json`. A subagent reviewing batch NNN writes `$W/fixes_NNN.json` (an empty list `[]` when it found nothing), so parallel reviewers never write the same file.

**Verdict, for every batch you read to the end:** `$W/reviewed_NNN.json`

```json
{"first": "901", "last": "1050", "defects": 4}
```

`first` and `last` are the `index` of the first and the last item of `review_NNN.json`, copied from it; `defects` is how many you reported, `0` included. `review-apply` refuses to run while a batch has no verdict, so a batch that was never read can't pass as "no defects". Write it only after reading the whole batch.

**A subagent also returns** (as its answer, in a few lines): the number of defects per category, the 3–5 most serious ones (before → after, why), and anything that concerns other batches: a name, a term or a recurring line whose wording differs from the glossary or from `repeated_at`. Don't edit `<output.srt>` and don't run `review-apply`.
