# Translating a batch

Read this before translating, in every session (also after resuming). It is also the whole brief for a subagent that translates batches: together with the paths (`$S` scripts, `$W` work folder, the glossary, the source file, the video) and the batch numbers, it is all the subagent needs.

**You translate.** Never call an external API or use an API key; write every translation yourself and save it with your file-writing tool.

## Before each batch

1. Read the glossary (`<folder>/.translate_work/glossary.md`): the film, the characters and their gender, who says `ty`/`pan` to whom, the terms and recurring lines already settled.
2. Read `$W/batch_NNN.json`:
   - `translate`: the subtitles to translate. Each has `max_chars` (its reading budget) and sometimes `earlier_cue` (the first occurrence of a recurring quote in the film).
   - `context_before` (last 10 of the previous batch) and `context_after` (first 5 of the next): **read-only**, so a sentence cut by the batch boundary keeps its meaning.
3. Read your translation of `context_before` in the previous `out_NNN.json`, so wording, gender and formality carry on.
4. For an item with `earlier_cue`, look up how that cue was translated earlier: recurring quotes and bookend scenes use the exact same Polish wording.

5. **Plan the hard places first**: read the whole batch as a scene and write `$W/plan_NNN.json` before `out_NNN.json`. List only the places where the *effect* matters more than the words, usually 5–10% of the cues, `[]` when there are none:

   ```json
   [{"from": "70", "to": "79", "kind": "speech", "goal": "the phone is a weapon, the brokers are soldiers: keep that one image to the end"},
    {"from": "88", "to": "88", "kind": "unsure", "goal": "'give me a pass': let it go this once, or a ticket?"}]
   ```

   - `kind`: `joke`, `wordplay`, `speech`, `poetry` (verse, songs, rhymes), `callback` (a line that must match an earlier or later one), `unsure` (you had to guess the meaning).
   - `from`/`to`: source cue indexes of this batch, from the setup to the punchline, not only the punchline.
   - `goal`: one sentence saying **what has to work in Polish**: the mechanism (two similar words, a mock title, an escalation), not *"a joke"*.
   - Settle the key Polish word or image for the whole passage now, then translate its cues around it. A running joke's wording also goes into the glossary ("Recurring lines").

   The marks go on to the review and the style pass. Mark everything and they mean nothing: `check` warns.

Batches are translated **in order, one at a time**: each builds on the previous one.

## Output: `out_NNN.json`

A UTF-8 list of `{"index", "src", "text"}`, one item per `translate` item, same `index`, same order. **`src`** is the first 3 words of that item's source text, copied as they are (skip `{xx: ...}` lines; a shorter cue: all of it). Write `index` and `src` first, looking at the source, then the translation:

```json
{"index": "280", "src": "John: Wow.", "text": "O rany."}
```

> [!CRITICAL]
> **One source cue = one translated item. Never merge, split, skip or reorder cues.** Each cue has its own time on screen. Merging cues 243+244 shifts every later translation one cue early, and splitting another cue later only hides it (the count is right, everything in between is shifted). If a sentence runs over two cues, its first part stays in the first and the rest in the second. Never leave `text` empty when the source has text. The `src` anchor is what catches a shift.

## Check the batch right after writing it

Before the next batch builds on it:

```
python "$S/subs_tool.py" check --out-dir "$W" --batch 3
```

- `src anchor mismatch` (error): the translations are shifted from the reported cue (`it is the text of cue 281`). Don't patch single cues: from the first wrong cue to the end of the batch, compare with the source one by one and retranslate or move the texts back, with a correct `src` for each.
- `count mismatch`, `index mismatch`, `empty translation` (errors): merged or missing cues, same fix.
- `shift_suspects` (warning): a run of cues whose texts fit the neighbouring source cues better than their own (`offset: 1` = each cue has the next cue's text). Look at it; if every text matches its own cue, go on.
- `too long to read`: over `max_chars`; condense it, unless the shorter wording would lose the sense of the sentence (then leave it slightly over).
- copied `{xx: ...}` lines or the marker, ` / ` instead of a line break, `—`/`–`, unbalanced tags.

Fix and rerun until clean. Then **update the glossary** with what this batch settled (see its sections: new characters and their gender, `ty`/`pan` pairs, terms, recurring lines, decisions) and report progress ("batch 3/7 done"). If your context is getting full, say so: a new session resumes from `status`.

## Unclear lines: screenplay, synopsis, audio, or video

When the text can't tell you the speaker's or listener's gender ("I was tired" → "zmęczony"/"zmęczona", "You're tired" → "zmęczony"/"zmęczona"), who talks to whom and how formally, whether "you" is one person or several, whether a line is one speaker or two, or what a line refers to — **do not guess** (especially on a scene change, phone/video call, off-screen voice, or a character's first line):

1. **Check the screenplay / synopsis first** if one was saved in `<folder>/.translate_work/` (see `glossary.md` → `Screenplay / synopsis`): it gives exact speaker names, stage directions and scene context without extra media cost.
2. **Listen to the audio clip** when you need the **speaker's gender**, off-screen/phone voices, tone, or whether two different people speak:

```
python "$S/subs_tool.py" audio "<source.srt>" "<video>" --index 214,388 --out-dir "$W/audio"
```

One short mono MP3 per subtitle (from `start - 2s` to `end + 2s`, configurable with `--pad 3.0` and `--track 0`). Open it with `read_file` to hear the voice directly. Audio is faster and more reliable than a still frame whenever two people share the shot or the speaker is off-screen.
3. **Look at the video** when you need the **listener's gender** (who is being addressed), who is in the room, or on-screen text:

```
python "$S/subs_tool.py" frames "<source.srt>" "<video>" --index 214,388 --out-dir "$W/frames"
```

One image per subtitle: a 3×2 grid at **-2s, -0.5s, 0 / +0.5s, +1.5s, +3s**, each labelled top-left, with the subtitle shown at that moment drawn at the bottom. `--offsets=-5,0,5,10,20,60` picks wider moments (note the `=`), `--no-text` leaves the subtitles out. Use audio/frames selectively when genuinely unsure (several indexes per call), and write what you learned into the glossary ("Decisions"). No video, or your tool refuses media: decide from the text.

## Translation style: film subtitles, not a transcript

A subtitle gives **the meaning, intent and tone** of a line, not every word: the viewer reads it while watching. Don't summarize the English sentence: write **the short line a Pole would say in this scene**. The test for every cue: *would someone say it like this, here, to this person?*

**How much shorter.** A professional Polish translation of a fast, talkative film kept about half of the English words (a median of 11 characters per second; almost nothing over 17). So in quick dialogue dropping 40–50% of the words is normal; in slow or sparse scenes, and where each word carries plot, shorten much less. This is a result of good phrasing, not a quota: never cut to reach a number.

**Budget.** `max_chars` is what a viewer reads in the subtitle's time (17 characters per second, spaces count, tags don't), for both lines together. It is a **ceiling, not a target**: aim for about three quarters of it (11–13 characters per second), so the viewer has time to watch the film. Over the ceiling: condense. Between the two: shorten when nothing is lost. Already short: leave it, don't cut for the sake of it. **The sense of the sentence has priority over the budget:** drop fillers, repetitions and names first, but when the only shorter wording loses or distorts what is said, keep the meaning and go slightly over the limit.

**Drop or shorten** when the scene doesn't need it: filler (*well, you know, I mean, like, okay, look*) and hesitation sounds (*uh, um, eee, yyy*: a `...` shows the pause), stutters and false starts; repetitions (*"No, no, no!"* → *"Nie!"*); subject pronouns (*"Nie wiem"*, not *"Ja nie wiem"*); names and forms of address once it's clear who talks to whom; tag questions (*right?, okay?*) that add nothing; what the picture shows; long-winded wording (*"Do you think you could possibly help me?"* → *"Pomożesz mi?"*).

**How to shorten** (from professional subtitles):
- **Keep the function of the line.** *"You get in there safe, all right?"* → *"Idź do domu."*
- **Fold several small sentences into one** (within a cue; across cues only by redistributing the wording, each cue keeps its own text). *"I'm married. I have a wife. Her name is Teresa. She cuts hair."* → *"Żonę. Ma na imię Teresa i jest fryzjerką."*
- **Answer and question carry each other.** Don't repeat in the answer what the question said.
- **Verbless sentences** in narration and lists: *"Next was a steam so I could sweat out the drugs still in my system."* → *"Potem sauna, żeby wypocić wczorajsze toksyny."*
- **Short sentences** instead of a chain of *że / który / ponieważ*; end a cue on a finished thought when the source cue allows it.
- **Empty lines** (*"Okay."*, *"Right."*, greetings, an echo of the previous line, shouts in the background): still translate them, as briefly as possible, because the cue count is 1:1. The review deletes the ones that add nothing.

**Never drop:** information the story needs (facts, names on first mention, numbers, times, places), the subject or key noun that the next line reacts to (e.g. *"physician's assistants"*, *"a pimp"*), negations and conditions (*"If I had missed the burial, then so be it"* must keep the condition, not just *"Trudno"*), the point of a joke or comparison (*"its green hull is the color of cash"* must keep the cash, not just *"ma taki kolor"*), irony, threats and promises, the character's register and emotion.

**Sentences split across two cues:** make sure both halves form one grammatical Polish sentence when read together—never drop the verb from both (*"Don't you ever put your hands..."* / *"- on my daughter again!"* → *"Nie waż się..."* / *"- dotknąć córki!"*, not *"Nigdy więcej... do mojej córki!"*).

**Rebuild the sentence, not each fragment.** Before translating a cue that ends mid-sentence, read the whole sentence to its end (it may run over 2–4 cues) and decide how it goes in Polish; then share it out over the same cues. The cue count and each cue's time stay as they are, but the Polish wording of every part may change, and a cue may end on a different word than the English one does. Never carry over an English construction just because the English cue breaks there:
- *"- Okay."* / *"- What I was doing wrong is"* | *"he doesn't think that I'm mixing them"* | *"- vigorously enough."* → *"- Okej."* / *"- Mój błąd polegał na tym, że"* | *"według niego mieszam je"* | *"- za słabo."*, not *"- Robiłam źle to, że"* (a literal *"what… is"*).
- *"So part of me maybe"* | *"is a little insecure that"* → *"Więc może"* | *"trochę się obawiam, że"*, not *"Więc po części"* | *"czuję się trochę niepewnie, że"*.

**Read the finished sentence as a stranger.** Put its cues together and read only the Polish: does every *siebie / swój / który / go* point at the right person, and is it still the same speaker's sentence? *"a broker that you can trust, and who can consistently make you money"* → *"i na którym stale zarabiasz"*, not *"i który stale na siebie zarabia"* (he earns for himself). *"as a rich man, when I have to face my problems"* stays in the first person, not *"gdy bogacz ma problemy"*. Whoever is addressed (one person or a group) stays the same through the speech.

**Speeches and tirades** live on rhythm and one running image. Find the image first, then build the Polish around it across the cues, with short, strong sentences, instead of translating clause by clause: *"Like a loaded M16 without a trained marine…"* | *"in the case of the telephone, it's up to each and every one of you"* | *"my highly-trained Strattonites"* → *"Jak karabin bez komandosa."* | *"Telefon to broń w waszych rękach,"* | *"komandosi Strattona!"*, not *"A w przypadku telefonu wszystko zależy od was"*.

**Spontaneous speech** (documentaries, interviews, reality TV, home footage): people start a sentence, change course and stack fillers (*"The world believes a reality about me that isn't true"*, *"What I was doing wrong is he doesn't think…"*). Translate what the speaker means in correct, spoken Polish: tidy the broken syntax as a Polish speaker would say it, don't reproduce it word by word (*"Świat wierzy w obraz mnie, który nie jest prawdziwy"*, not *"Świat wierzy w pewną rzeczywistość o mnie"*). Keep false starts only when they matter (hesitation before a confession, someone interrupted). Watch for English words with no direct Polish twin: *insecure / an insecurity* → *"mam kompleks"*, *"obawiam się"*, not *"niepewność"*; *"Pick your piece wisely"* → *"Dobrze wybierz kawałek"*; *"There's not just plans, there's plans in the works"* → *"To nie tylko plany, już nad nimi pracujemy"*.

**Translating from a reference line** (`[en: BRAK NAPISÓW ...]` marker): there is no English to lean on, so be extra careful with words whose meaning depends on context (Spanish *"Así sabemos…"* = *"Dzięki temu wiemy…"*, not *"Tak wiemy…"*). Read the cues around it in both languages first.

**Register follows who speaks**, not only the film: a news anchor, a quoted newspaper article or a court ruling uses neutral written Polish (*"zacznie odbywać karę"*, *"został oskarżony"*, *"patologiczna kłamczyni"*); casual words (*"odsiadka"*, *"ma zarzuty"*, *"kłamczucha"*) only in casual speech. The glossary's "Registers by source" line says which voice gets which register.

**Natural Polish, not a calque.**
- Polish idioms and interjections: *"It's raining cats and dogs"* → *"Leje jak z cebra"*, *"I'm on it"* → *"Już się robi"*. Avoid anglicisms like bare *"Wow."* (especially in period or adult dialogue) — use natural Polish by tone: *"O rany."*, *"No proszę."*, *"Nieźle."*, *"Niesamowite."*, *"O kurczę."*.
- Everyday vocabulary that fits the speaker, varied the way people talk (money among brokers: *forsa, kasa, dolce, patyki, kawałki*), instead of one dictionary word every time.
- Wordplay: recreate the effect, not the words (*"I'm the senior broker here. He's just a worthless piker."* → *"Ja jestem senior broker, a on senior cykor."*). When it can't be kept: a Polish joke with the same function across all cues of the exchange (e.g. *"but"* / *"butt"* + *"No God but God"* → *"tylko"* / *"tyłki"* + *"Nie ma boga, tylko Bóg"*). Unknown cultural references: a general equivalent (*"a real Benedict Arnold"* → *"zdrajca"*).
- Units: metric when the exact number doesn't matter (*"a mile away"* → *"kawał drogi stąd"*); keep numbers that matter for the plot or joke. Money keeps its currency, written the Polish way after the number: *"60 mld dolarów"*, *"pół miliarda dolarów"*, *"200 euro"*, never *"$60 mld"* or *"60 mld $"*.
- **Titles of films, series, books, songs and shows:** a Polish title only when the glossary ("Film" → `Polish title`, or "Titles and real-world references") or a check you made says it is the official Polish title; otherwise keep the original title. Never make up a Polish title, translate the film's own opening/closing title card literally when an official Polish release title exists, or reuse the title of a related work; a known Polish title is used throughout (*"The Dropout"* → *"Zepsuta krew"*, the series' Polish title). Inner titles inside a quotation go in `»...«`. Add each title you settle to the glossary.
- **Technical and legal terms:** translate the thing, not the words (*"patient testing"* → *"badania krwi pacjentów"*, not *"badania na pacjentach"*, which means experimenting on patients). When unsure what a term means in the film's field, check it.
- **Numbers and quantities:** never drop a number to fit the reading budget; use digits (*"45?"*) if words are too long.
- **Swearing and crude slang — never bowdlerize:** natural Polish of the same strength and register, never stronger, but **never sanitize or euphemize** sexual slang or insults (*"got his first hard on"* → *"pierwszy raz mu stanął"*, not *"poczuł krew"*; *"best fucking head"* → *"najlepszy lód"*, not *"najlepsza zabawa"*; *"side-chick"* → *"kochanka na zastępstwie"*).
- **Swearing: fewer, not milder.** English repeats *fucking* as a filler; Polish doesn't. Drop the repeated ones that only add rhythm and keep a strong word where it carries anger, contempt, a threat or the joke (*"Fuck the clients."* → *"Chuj z klientami."*). Don't paste *", kurwa,"* where English has *fucking*: a Pole puts the force into the verb, the noun or the whole phrase (*"go get a job at fucking McDonald's"* → *"to zapierdalajcie do McDonalda"*, not *"idź, kurwa, do McDonalda"*; *"Don't you fucking touch me!"* → *"Łapy przy sobie!"*). The inserted form is fine now and then, not as a habit. A character who swears constantly must still sound like it in every scene. An insult aimed at a person stays aimed at them (*"Fuck you!"* → *"Pierdol się!"*, not a bare *"Kurwa!"*).
- **Echoes and callbacks:** when a speaker repeats or questions a word from the previous line (*"The word for that is 'providence'."* → *"The word for what?"*), both lines must use the same Polish word (*"Jest na to słowo: «opatrzność»."* → *"Jakie słowo? Na co?"*).
- **Short follow-up questions:** English points back with a bare preposition (*"Of what?"*, *"For what?"*, *"Like what?"*); in Polish a bare *"Czego?"* loses the referent and sounds rude. Repeat the noun or use the natural Polish question: *"I need a photo." - "Of what?"* → *"Zdjęcie czego?"*; *"Like what?"* → *"Na przykład?"* / *"Co takiego?"*; *"For what?"* → *"Po co?"*. Always read a 1–2 word question together with the preceding line.

**Faithful translation** when the user asked for it ("dokładne", "wierne", "bez skracania"): the shortening advice above does not apply. Translate everything, drop only pure filler, still within 2 × 42 characters.

## Format rules

- Keep tags (`<i>`, `<b>`) and line breaks; a line break is always `\n`, never ` / `.
- Plain hyphen `-` for dialogue and pauses, never `—`/`–`. Two speakers: each on their own line starting with `- `.
- At most 2 lines of ≤ 42 characters (50 at worst), broken at phrase boundaries or after punctuation; correct spacing.
- Gender and formality follow the characters (glossary).
- An empty source `text` stays empty.
- **Merged source:** `{xx: ...}` lines are only a reference (gender, formality, number, idioms, who speaks to whom; `{sdh: ...}` names the speaker). For the `[en: BRAK NAPISÓW ...]` marker, translate the reference line. The output contains **only** the Polish subtitle: never the `{xx: ...}` lines or the marker.
- **Unbracketed SDH & language labels** (common in French or non-English tracks): strip language labels (`En japonais :`, `En anglais :`) and speaker labels (`- Mari :\n- ...`) from spoken cues, keeping only the dialogue. Never translate standalone sound/action descriptions (e.g. `Mari écrit au tableau.`, `Un coup.`, `Les grillons chantent.`) unless the user asked to keep SDH — flag them in the glossary/notes or delete them in the review pass (during batch translation, keep the 1:1 cue count and mark or leave for review deletion only if needed, or check `reviewer.md`).
