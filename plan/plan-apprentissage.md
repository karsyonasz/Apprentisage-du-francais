# Plan d'apprentissage du français — Kars

**Date de création :** 2026-06-26
**Statut :** design validé (en attente de mise en œuvre)
**Type :** spec de conception + plan vivant

This document is both the **design spec** (to review before we build anything) and the **living plan** you'll log against. It will be revised as you progress.

---

## 1. Goal & guiding principle

**Primary goal:** conversational fluency in French.
**Engine:** reading and writing build the confidence and accuracy that feed speaking. Input (reading/listening) and output (speaking/writing) reinforce each other.

**Pedagogical backbone — Nation's Four Strands** (research-validated balance):
1. **Meaning-focused input** — reading & listening you *mostly* understand (Krashen, *i+1*).
2. **Meaning-focused output** — speaking & writing to communicate real meaning.
3. **Language-focused learning** — deliberate grammar/vocab/pronunciation study.
4. **Fluency development** — doing easy things fast, building automaticity.

Layered on top: **spaced repetition** (Anki) for retention, and the **2h/week tutor lesson** as the highest-value output + correction strand — the one thing that can't be done alone.

The folder today is ~90% strand 3 (grammar exercises). This plan **rebalances** toward output and input.

---

## 2. Level baseline (assessed 2026-06-26 from the FLE exam)

**Pattern: comprehension is well ahead of production.**

- **Strong (B1, touching B2):** grammar *theory* (justified imparfait vs passé composé, subjunctive triggers, passé composé for punctual actions); *vocabulary nuance* (emmener/amener/apporter all correct after self-correction; understood every verlan/argot term — tromé, ouf, thunes, meuf, péter un câble, avoir la dalle).
- **Weak (A2–B1, the real work):** pronoun selection under pressure (en/y/dont/relative pronouns — visible hesitation); agreement & contractions (*ses argent* → son argent; *au arret* → à l'arrêt; missed *allés*); spelling/accents (de-prioritized — see §5).

**Working baseline (by your preference, start simple and build):**
- **Production (speaking/writing): A2.**
- **Comprehension (reading/listening): B1.**

Implication: input material may run a little above A2 (esp. scaffolded), while production targets start at A2 and climb. You do **not** need more grammar theory — you need **output reps, accuracy, and speed.**

---

## 3. Weekly routine (45–60 min/day target, 30 min/day floor)

**Floor rule:** on a brutal day, do at least **30 minutes** (Anki + input). Consistency beats intensity.

### Mon–Fri — daily core (~25 min) + one rotating focus (~20–30 min)

**Daily core (every weekday):**
- 🔁 **Anki — 10 min** (language-focused + retention). Keystone habit.
- 📥 **Input — 15 min** (meaning-focused). Alternate reading and listening across the week.

**Rotating focus:**

| Day | Focus | Strand |
|-----|-------|--------|
| **Mon** | Grammar tied to the week's tutor-lesson topic (one exercise from `grammaire/`) | Language-focused |
| **Tue** | Writing — ~150-word entry/prompt → saved in `expression-ecrite/` | Output |
| **Wed** | Listening + **shadowing** (repeat aloud after native audio) | Fluency + pronunciation |
| **Thu** | Deep reading — *Vol de Nuit* chapter via the 5-step loop; harvest 5–10 words | Input |
| **Fri** | Speaking prep — record yourself / make notes for the lesson | Output |

### Sat & Sun — light (~10 min or rest)
Just Anki to keep the streak; optional *easy* re-reading/re-listening. No new material.

### Tutor lesson (2h/week) — the output + correction powerhouse
Bring the week's writing and speaking-prep for correction. Drop lesson notes into `grammaire/cours/`.

### Speaking — deliberately over-weighted (it's the goal and the hardest to self-start)
- **Daily:** 5 min self-talk out loud (narrate your day, think aloud in French).
- **Weekly:** one low-pressure exchange via **Tandem** or **HelloTalk** (free phone apps pairing you with natives), and/or AI conversation practice.

---

## 4. Folder organization

```
Frans/
├── README.md                       ← le hub : plan + mode d'emploi
├── CLAUDE.md                       ← coaching stance (standing AI instructions)
├── plan/
│   ├── plan-apprentissage.md        ← THIS document
│   └── objectifs.md                 ← jalons + journal des niveaux (level history)
├── suivi/
│   ├── journal-hebdomadaire.md      ← weekly reflection (3 lines/week)
│   ├── suivi-progression.xlsx       ← scores, level, streaks, error-types
│   ├── anki-stats.md                ← Anki snapshots (via AnkiConnect or manual)
│   └── mots-a-ajouter.md            ← vocab inbox → empty into Anki on Thu/Sat
├── grammaire/                       ← existing exercises, by topic
│   ├── cours/                        ← tutor lesson notes (any format)
│   ├── negation/
│   ├── pronoms-relatifs/
│   ├── subjonctif/
│   ├── prepositions/
│   ├── verbes-deplacement/           (emmener/amener/apporter…)
│   ├── temps-verbaux/                (plusieurs temps)
│   ├── on-nous/
│   ├── periphrases-verbales/
│   ├── adjectifs-demonstratifs/
│   └── registre-argot-verlan/        ← B2+ stretch material
├── expression-ecrite/               ← dated writing, with corrections
├── lecture/
│   └── vol-de-nuit/                  ← bilingual chapters (from the zip)
├── examens/                         ← FLE exam + future /frans-check results
└── ressources.md                    ← podcasts, apps, Anki setup, sites
```

Existing `.docx`/`.pdf` files are **moved** into the right topic folders — nothing deleted.

---

## 5. Pronunciation policy (and accents)

- **Pronunciation is a primary focus**; written accent typos are **not** corrected.
- **But accents encode sounds:** é / è / ê / e are different sounds; a/à, ou/où, sur/sûr change meaning. So accents drop out of *writing correction* but stay part of *pronunciation learning*.
- **Honest limit:** the AI cannot hear you. Pronunciation training therefore relies on:
  1. **Shadowing** native audio (Wed slot).
  2. **Your tutor's ear** — highest value, irreplaceable.
  3. **Anki cards with audio** (Forvo / TTS).
  4. **Rules I can drill** — *e* caduc, liaison, élision (the theory side).
  5. *(Optional)* you record yourself; we discuss what you noticed.

---

## 6. Reading — two tracks

**Guided (hard text + scaffold):** *Vol de Nuit* via the bilingual units and the documented 5-step loop (cold French read → bridge with English → warm re-read → closed-book self-test → harvest 5–10 words). This is the **Thursday** slot. Chapters 1–3 are ready; **4–23 will be generated on demand** (a job a skill can do later).

**Independent (easy text, no crutch):** builds reading-without-translation muscle. Ladder:
1. **Now (B1):** *Le Petit Prince*, *Le Petit Nicolas*, **Olly Richards — *Short Stories in French for Beginners***.
2. **Bridge (B1→B2):** BD — *Astérix*, *Tintin* (pictures carry meaning).
3. **News (daily):** RFI *Journal en français facile*, *1jour1actu*.
4. **Stretch (B2):** *Vol de Nuit* read with less reliance on the English column (the long-term reward).

---

## 7. Tracking & automation

### What we record
- **`suivi-progression.xlsx`** — one row/week: date, days practiced, Anki streak, exercise scores (%), self-rated confidence 1–5 per skill (parler/écouter/lire/écrire), recurring **error-types**, milestones hit.
- **`journal-hebdomadaire.md`** — 3 lines/week: what went well, what was hard, next week's focus.
- **`objectifs.md`** — dated level estimates over time (the curve).
- **`anki-stats.md`** — Anki snapshots.

### Correction protocol (colors + error-type)
Renders in VS Code / Obsidian / browser markdown preview:
- <span style="color:#1f6feb">**Blue = your original answer**</span> (kept, never deleted)
- <span style="color:#cf222e">**Red = the correction**</span>
- <span style="color:#1a7f37">**Green = what you got right / praise**</span>
- **`Type d'erreur`** tag: `pronom` | `accord` | `temps` | `lexique` | `prononciation` | `syntaxe` (**not** accent-typos)
- One-line **`Pourquoi`** explanation.

Error-types are logged to the spreadsheet so recurring mistakes surface and `/frans-drill` can target them.

### Slash-command skills (to be built)
- **`/frans-log`** — end of session: asks what you did, updates weekly log + spreadsheet row, keeps streak; pulls Anki stats via **AnkiConnect** (add-on, local API at `localhost:8765`) when Anki desktop is open, else logs two numbers manually. ~30 s.
- **`/frans-check`** — monthly: generates a short level-appropriate writing prompt + pronoun/conjugation drill, scores accuracy %, estimates CEFR level, appends a dated row to `objectifs.md`.
- **`/frans-week`** — Sunday: reviews the week's log, shows progress, sets next week's grammar focus from the tutor topic, and can **fetch** one exercise from a free site (Le Point du FLE, Lawless French) on that topic.
- **`/frans-drill`** — point it at a weak topic (from logged error-types or a tutor exercise); it generates progressive targeted practice, checks answers, explains errors, and marks the topic "mastered" once you're consistent.

---

## 8. Coaching stance (→ `CLAUDE.md`)

The AI works as a **demanding coach**:
- Always corrects French errors (per §5 protocol; ignores accent-typos).
- Gives **honest, uninflated** level estimates — no grade inflation.
- Pushes back on weak plans and weak answers; constructive but direct.
- Holds you accountable to the routine and the 30-min floor.
- Praises **effort and real progress**, not mediocrity.

> **Constructive criticism is a core value of this collaboration** — surfaced proactively, not only when asked.

---

## 9. Tools & setup

- **Anki** (free desktop from `apps.ankiweb.net` + AnkiMobile/AnkiDroid). Create an **AnkiWeb** account to sync. Install the **AnkiConnect** add-on for stat-syncing. Seed a **top-2000 French frequency** shared deck (suspend all, unsuspend ~20/day); create deck **"Frans – mes mots"** for words mined from reading. ~15–20 new cards/day.
- **Listening:** *InnerFrench*, *Coffee Break French*, *Piece of French* (podcasts); RFI *en français facile*.
- **Reading:** see §6.
- **Speaking:** Tandem / HelloTalk.
- **Grammar (free):** Le Point du FLE, Lawless French, francaisfacile.com, TV5Monde « Apprendre le français ».

---

## 10. Milestones (from A2)

- **Baseline (2026-06-26):** A2 production / B1 comprehension.
- **M1 — "Confident A2" (~3 months):** hold a slow 3–5 min lesson conversation without freezing; pronounce high-frequency words recognizably; finish *Vol de Nuit* ch. 1–3 via the loop; ~500 Anki mature cards.
- **M2 — "Into B1" (~6 months):** narrate past events in speech; read *Le Petit Prince* independently; clear liaison/*e*-caduc when reading aloud.
- **M3 — "Solid B1" (~12 months):** discuss everyday topics fairly fluently; read BD (*Astérix*) unaided; read *Vol de Nuit* with less reliance on the English column.

(DELF certification can be added as an explicit target later if desired.)

---

## 11. Implementation checklist (after spec approval)

1. Create the folder structure (§4); move existing files into topic folders.
2. Unzip *Vol de Nuit* into `lecture/vol-de-nuit/`; update its README's Clozemaster references → Anki.
3. Write `CLAUDE.md` (coaching stance, §8).
4. Create `suivi/suivi-progression.xlsx`, `journal-hebdomadaire.md`, `objectifs.md` (with baseline), `anki-stats.md`, `mots-a-ajouter.md`.
5. Write `README.md` (hub) and `ressources.md`.
6. Build the four skills: `/frans-log`, `/frans-check`, `/frans-week`, `/frans-drill`.
7. Set up Anki (frequency deck + AnkiConnect + sync).
8. Run a first `/frans-check` to confirm the baseline.
