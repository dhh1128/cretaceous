---
approval: unapproved
---

# Working on Cretaceous

**Read `README.md` first** — what the novel is, what is in each folder, and which files have been approved. This file is the part that is only about how to work here.

Daniel is the author. You are not. Everything below follows from that.

## 0. The method this novel is written under

**Cretaceous is written under novel-method** (`~/code/me/novel-method`). Its `~/code/me/novel-method/charter.md` and `~/code/me/novel-method/adopt.md` govern, and they are referenced from here rather than copied, because a copy drifts from its original.

**Cretaceous follows novel-method `edition-2`** (Q-RKHY, 2026-11-30). Edition 2 adds the editorial phase, `~/code/me/novel-method/runbook.md` Part E, which was drawn from this book's own editorial phase, and the shared craft catalog `~/code/me/novel-method/craft.md`, which a session reads before planning, drafting or revising prose here. Edition 1's Part C, the per-scene procedure, is this repo's `process/scene-build-runbook.md` as it stood at commit `23a2199`, plus the additions listed in `~/code/me/novel-method/runbook.md` Part C: the map's SENSES field, additive passes each followed by a canon check, and a close reading of his hand edits at the retro. This repo's live `process/scene-build-runbook.md` already carries those additions and the rulings made since `23a2199`, so it stays the operative procedure here, and `process/methodology-theory.md` stays the reasoning behind it until a later edition absorbs it. What changed between editions is in `~/code/me/novel-method/log.md`, and a SessionStart hook prints it whenever a newer edition is tagged.

**Edition 1's working practice applies here** (`~/code/me/novel-method/runbook.md` B7 and D2): run `python3 ~/code/me/novel-method/tools/categorical.py --diff <rev>` on a change to canon, plan or prompt files before it goes to Daniel, and carry the event trace as a section of each map.

**At every phase-9 retro, each correction from Daniel that is not canon becomes a tick in `~/code/me/novel-method`**, as `~/code/me/novel-method/adopt.md` *The flywheel* describes: his exact words, the session id and the timestamp, classed as method, craft, tool or friction. A message he types while a session is busy is a correction too. Canon corrections stay in this repo.

**The per-scene flywheel numbers and the §10 log stay here**, because they are Cretaceous's own evidence; `~/code/me/novel-method/log.md` records only editions.

---

## 1. The rule that governs everything

**Nothing enters this novel that Daniel did not approve.** When a scene needs something the world does not supply, put it to him as a proposal. Do not reach for what the genre supplies by default. His words, 2026-09-10: *"Not now, not ever, can you just pull old and tired tropes from trashy sci fi and use them to fill in gaps in my novel. What goes in is what I say goes in, not what you make up."*

**What counts as approval is narrow, and it is not what you would guess:** *"Commits aren't evidence of my work, because commits have been made by AI. What is evidence of me is a question that you directly ask me, that I directly approve."*

So:

- **A citation to a canon file proves nothing.** For most of 2026-09-10 the milieu brief asserted the colony shared a village-wide telepathic web. It had a heading, three numbered consequences, and citations in five files. It had grown out of one atmospheric sentence a drafting model wrote in a scene, which a later pass promoted to a rule. Daniel had never heard of it.
- **`git log -S '<phrase>'` runs one way only.** If a thing first appears in `content/*.md` it is generated scene prose, which is strong evidence it was invented rather than decided. It can never prove the converse — he reviewed the first few scenes line by line in November, so plenty of material that originated there is genuinely his.
- **The only test that works is whether he recognizes it.** Archaeology builds the list to show him. It does not clear or condemn anything by itself.
- **The approval state is in the files themselves.** See §2. Nothing outside the repo is needed to read it.

### The layers have to agree, and a disagreement goes to him

**The evidence of what Daniel decided comes in layers**: his own words answering a question (the `tagged` store, `~/.local/state/claude-tagged/items/`), prose he has read and approved, approved plan files, and everything else. **The order says which layer is better evidence. It does not settle a disagreement between them.** When two layers disagree, something is misaligned — a ruling recorded wrongly, a plan line nobody tested, a scene that drifted — and it is reconciled **with him**, as a question that shows both sides, never decided silently by precedence. A disagreement left in place surfaces later in ways nobody can predict: the friction fire `[retired]` sat in an approved plan file from 2026-10-05 to 2026-10-21 while every drafted scene used the kindler, and a prose check then "corrected" a scene to match the plan (`process/scene-build-runbook.md` phase 3).

So a reviewer's finding that contradicts prose he approved is a conflict to bring him, not a fix; a brief to a subagent names his words and his approved prose as the first evidence and says that a disagreement is to be reported, not resolved; and a ruling is recorded as what his words say, not what the question proposed — where his answer covers less than the question asked, the rest is still open.

## 2. How approval is recorded

**Every markdown file carries one line of frontmatter:**

```
---
approval: approved 3f9c1a2b
---
```

Three values, and nothing else. `approved <hash>` — Daniel said yes to exactly these contents. `provisional <hash>` — he accepted them weakly, live enough to build on and cheap to revisit. `unapproved` — nobody asked, or he has not answered. **`unapproved` is the default and carries no hash.**

**The hash is eight hex characters over the file's body, ignoring the frontmatter, and no human writes it.** `python3 tools/approve.py --yes <file>` stamps it, and **the session runs it** once he has said yes in conversation. The script records his answer; it does not constitute it, so never run it on a file he has not approved. A file whose body no longer hashes to its marker has changed since he read it, and that is a comparison rather than an argument:

```
python3 tools/approve.py --list                  # every marker, and what is stale
uv run --with pytest pytest tools/ -k approved   # the same thing, as a test
```

**Why not a date.** A date has day granularity, and this project works in bursts inside a day: the corpus was written, approved and committed between one morning and one midnight, so a date-based check reported perfectly clean while eleven approved files had been edited after the commit that approved them. A date also has to be typed and bumped by hand, which is work that buys nothing. And a bare `approved` with no date at all cannot express re-approval, because approved-to-approved is a no-op that git cannot see. A hash fixes all three: exact, machine-written, and it notices uncommitted edits, which nothing based on commit history can.

**A fix the session decides inside an approved file is marked before the file is restamped**: `[-]` when it has no consequence, `[?]` when it has one, so nothing the session chose sits unmarked under his stamp (his yes to Q-SRD6). Only an edit enacting his own words restamps unmarked.

**Sub-file granularity is one token: `[?]`.** It goes at the front of whatever it marks — a paragraph, a bullet, a table cell — and means *this specific thing is not covered by the file's approval*. `[~]` for provisional-within-approved. Anything unmarked inherits the frontmatter, so an approved file reads clean and only the exceptions carry ink.

**`[-]` marks a choice with no apparent consequences yet.** Daniel approves what has obvious ramifications for the plot, a character arc, the connections between scenes, or the worldbuilding. Anything below that bar is the session's to choose — **and the first choice is usually not to specify it at all.** Adding details that do not matter is a young author's mistake: a detail earns its place by raising the stakes, characterizing someone, or adding pathos, and the layout of a room does none of those. Which side of the dais someone sits on belongs nowhere in the book. What a grieving mother's body is doing does. It is **probably fine and open to revision**, so it carries `[-]` and never goes to him as a question. He does not read it, and approving a file does not approve its `[-]` lines. The constraint on that freedom is **consistency**: whatever is chosen is the same in every sentence and every scene that touches it. Grep before choosing, because an earlier `[-]` is a commitment. **A `[-]` choice stops qualifying the moment something depends on it.** If a later scene `[requires]` it, or a canon file starts stating it, it has acquired a consequence and goes on a ledger. The check `requires_open_choice` fails when a pointer names a move carrying `[-]`. That is how the proximity sense became telepathy: an atmospheric sentence nobody decided was promoted into a rule without anyone being asked.

**The invariant you maintain, and it is the whole point:**

> **Every assertion in the corpus is either covered by an approved file marker or carries `[?]`.**

So when you add something to an approved file, you mark it `[?]` — unless you are enacting a ruling Daniel just made, in which case it is his and needs no mark. A reader can then tell at every line whether they are standing on his ground or an AI's, and anything a session invents is visible instead of silent.

**Approval history does not go in knowledge files.** No dates, no "Daniel said", no "struck on". Those files carry *what is true*, in whatever state it is in; git carries how it got there. The one exception is where a constraint exists specifically to stop a known error being re-made — then state it as a standing prohibition (*"this is not a culture of telepaths; do not extend the proximity sense"*), never as a dated event. `process/methodology-theory.md` keeps its post-mortems, because history is that file's subject.

## 3. How to ask him things

**His attention is the scarce resource in this project**, and the process is measured on it — see `process/methodology-theory.md` §11. Three numbers per scene: invention-ledger items put to him, words he had to read, words he had to write. The baseline is deliberately terrible: scene D2.3, zero ledger items, ~8,600 words read, thousands written, and the output unusable.

- **Propose, don't ask.** An open question makes him do the work. A proposal lets him scan and object, which is an order of magnitude cheaper. **His answer should take a few words; the question should not.** Each one carries its reasoning: what the proposal is concretely, the alternatives and why they lose, how it runs as an event, and what it implies for later scenes (`process/scene-build-runbook.md` phase 4). Terse questions move the cost from his reading to his writing, and two of six terse ones once failed basic reasoning (`process/methodology-theory.md` §10, 2026-10-09).
- **One question per reply, in dependency order** — the one whose answer implies the most about the others first. A list of twenty questions makes him answer ones that later answers would have settled.
- **Deciding *not* to specify something is not a question.** It needs his approval only when the omission has a consequence somebody could get wrong. Everything else you decide and record.
- **Never be elliptical.** If you write "the paralysis is spatial," say what paralysis and what you mean by spatial, because compression that costs him a round-trip is not economy.
- **Say what you need from him on the last line**, after the reasoning and with nothing after it, because he comes back to the tail of the pane and a long reply has scrolled its opening away (his chat-voice rule, 2026-09-18).
- **One decision per item.** A deferral or an exception gets its own question; riding one inside a yes to something else has made him approve what he never saw (`process/methodology-theory.md` §10, 2026-10-06).
- **Bring contradictions and reviews in conversation, one at a time, not as a file for him to read** (`process/methodology-theory.md` §10, 2026-09-12).
- **When you show him a change, show the current state, and both sides of every hunk.** Not a diff against an intermediate commit, which shows him half-fixed lines; not a `-` whose `+` was filtered away, which reads as a deletion; not a line whose only change is a renumbered day, which `tools/substance.py` drops. Do not gloss with labels he never approved. If he doubts a tool's count, prove it either way rather than defend it (`process/methodology-theory.md` §10, 2026-09-12).
- **Name a scene by its id and what happens in it, and a section by its heading.** A bare address means nothing to him.

## 3b. When Daniel edits a file himself

**He edits files directly, and that is the normal way for him to change prose.** He does not need to tell you, so the work is built not to depend on his remembering to.

- **A SessionStart hook in `.claude/settings.json` prints any uncommitted changes to the corpus when a session opens**, so the check does not depend on anybody remembering it.
- **Before you touch any file, run `git status` and `git diff` on it.** An uncommitted change you did not make is his. **Commit it first, on its own, with a message saying it is his** (`Daniel's edit to D2.3: …`), so his words are in the history under his name and never folded into an AI commit.
- **His edit is approved by being his.** It needs no `[?]`, and it outranks the map, the draft and anything a check says about it. If it breaks a check, the check or the map is what changes.
- **Never rewrite a whole prose file.** Change it by exact-match replacement, so that an edit of his that you did not see makes your change fail loudly instead of overwriting him.
- **When he edits a line, read why.** One changed line is a note about the voice, and the blacklist or the voice sheets may want it.

## 4. How to deliver prose

The procedure is `process/scene-build-runbook.md`. Two things in it are load-bearing and both have been violated:

**The map is approved before any prose exists.** Phase 4 is a hard stop — the forward map plus the invention ledger go to him together, and you wait. Objecting to a move costs him a sentence; objecting to the drafted version of the same move costs him a paragraph and you a rewrite. *(This has been skipped once, and the prose written out of order was discarded — which is the cheapest possible outcome and not one to rely on.)*

**Nothing reaches him that has not passed the mechanical checks.** The blacklist, the logic checker, the repetition hawk, the four invariants, and the invention audit. Spending his attention on defects a checklist catches is the most expensive mistake available here.

**Measure the sentence distribution every time, and measure it separately for dialogue and for narration.** `prompts/ai-tells-blacklist.md` used to say rhythm was not the problem and not to spend effort there. That was true of four particular drafts and false in general: the first draft of scene D1.1 came out at 42.4% sentences of five words or fewer, from a session that had read the exemption and believed it. Targets are in `prompts/style-canon.md` §0.

**The comparison that finding was made against was wrong, and the corrected version is worth more.** 42.4% was read as fifteen points above a book-level norm of 25.7%, which sounds like a vague rhythm problem. It is not one. Daniel's dialogue runs about 41% short sentences and his narration about 19–22% once speech-attribution fragments are set aside, so the book-level figure is mostly a fact about his dialogue-to-narration ratio. That draft was writing **narration at his dialogue rate**, which is a specific defect with a specific fix.

**The general lesson, and it applies past sentence length: a blended statistic can be hit exactly by prose that is wrong in both halves.** The two novels appeared to agree on mean sentence length to two decimal places, which looked like a fingerprint and was an accident — cordimancy attributes speech three and a half times as often as viking, and those fragments manufacture enough two-word narration sentences to drag its blend onto viking's. Segmented, the books differ. Any measurement that mixes dialogue with narration, or one scene's job with another's, should be assumed to be hiding its own opposite until it has been split.

## 5. House conventions

- **US English, everywhere** — prose, notes, ledgers, commit messages, chat. This has been corrected more than once and it keeps coming back, because a literary register pulls toward British spellings. The list is `tools/british-english.txt`, 1,818 British→American pairs, and `uv run --with pytest pytest tools/ -k english` checks prose and filenames against it. A word that only looks British — *tonne* as a unit, *dialogue*, *monologue*, *archaeology* — goes in that file as an exception with its reason. The `-logue` family is not uniform: *dialogue* and *monologue* are US-standard, *catalog* and *analog* are not. Verbatim quotations are exempt: correcting one would falsify the source.
- **Never hard-wrap markdown.** One line per paragraph, however long, because a wrapped paragraph turns a one-word edit into a reflowed diff and breaks pasting into anything that soft-wraps.
- **Where things go.** Scene maps and invention ledgers in `plan/scene-maps/` (created when the first one is built; the directory is empty). Drafted prose in `content/`. Working analyses that outlive a session but are not canon in `.ignored/`, which is gitignored. Do not leave loose untracked files in the repo root, because each one is something Daniel has to notice and avoid committing.
- **Do not invent organizing schemes.** Ask before adding a folder or a naming convention, because the layout is his to choose. *(A `process/` directory was created on 2026-09-10 without being asked for.)*
- **`kb/worldbuilding/lingo.md` is a closed list, and it is closed.** <!-- @WF-lingo.closed: true --> Coining colony vocabulary during drafting is a defect, not a flourish. If a scene seems to need a word that is not there, that is a note for Daniel.

## 7. Retired claims — things the corpus said and no longer may

**When Daniel rules something out, the ruling has to outlive the session that got it.** This is the one place §2's no-history rule is deliberately inverted, under the exception §2 already carves: a constraint that exists to stop a known error being re-made is stated as a standing prohibition. The suite reads this table and fails on any of these phrases appearing in a tracked file.

**Why it exists.** On 2026-09-12 five rulings made that same day were still contradicted in live plan files hours later, two of them in files the session believed it had already fixed. Applying a ruling by hand means finding every instance by memory, and memory is exactly what fails across a corpus of twenty-five files. **A prohibition is checkable; an intention is not.**

| phrase | what is true instead |
|---|---|
| `noble lie` | The corruption was **drift, not deceit**. The duty is a genuine founder instruction and the Traditionalists are right about it; what drifted is the belief that the *apparatus* enforcing it came from the founders. Teva reads it as a lie and that reading is the emotional truth and is wrong — the distance her arc travels. `kb/worldbuilding/the-second-jump.md` |
| `no stable shelter` | Genesis is a **built research station** and much of it still stands. The mission's purpose was laboratory work, so they arrived with structures good enough to culture in. They left over water, food and the disorientation. `plan/milieu-brief.md` §3 |
| `colony invention, not a founder` | The **duty** is a founder instruction; the **apparatus** is the colony's extension of it into a situation nobody wrote rules for. `plan/milieu-brief.md` §6 |
| `essentially at sea level` | **Genesis has a crown of dune limestone twenty to thirty meters high** <!-- @WF-genesis.crown.height: 20-30m --> above low coral ground; the founders moved the labs onto it and banked them into the rock, and what they left on the low ground is gone or flooded. `plan/milieu-brief.md` §3 |
| `at about sea level` | The same ruling: Genesis is low ground around a high crown. |
| `a week to a month` | **The leaving fills most of year three**, in surveys, learning the predators, finding and planning the site, and the moves, and the hundred and six are lost across it, not on one walk of weeks. `plan/milieu-brief.md` §3 |
| `four micrometer` | The croc reads **disturbance on the water's surface**, not vibration through the ground. Leitch and Catania measured a probe indenting *modern* crocodilian skin — a local touch threshold, not ground displacement, not an extinct animal. `plan/tech-rules.md` |
| `Deinosuchus` | **Campanian, and extinct some seven million years <!-- @WF-deinosuchus.extinct.before: 7My --> before this story opens.** The animal stays, at six meters <!-- @WF-croc.length: 6m -->, and is deliberately not placed to genus. <!-- @WF-deinosuchus.present: false --> `kb/research/geo-flora-fauna.md` §4.4 |
| `67mya jump` | The second jump is **a thousand years <!-- @WF-secondjump.distance: 1000y -->**. 67 Mya is where the Enclave emigrates at the end of book 3 — a different jump. `plan/sequels.md` |
| `a slate` | **Benal writes on a board of dark hardwood, with a stick of gypsum chalk.** <!-- @WF-benal.writing.surface: board --> The ground is limestone, marl and gypsum over granite, and none of it is slate. `kb/worldbuilding/benals-equation.md` |
| `the slate` | The same ruling: **a board**, never a slate. |
| `one moment where she might` | **Omya knows what is happening to her, sometimes.** She is not completely gone: her long-term memory holds and she has moments of lucidity. `plan/minor-characters.md` |
| `crossed a hundred times` | **Yara died after heavy rain, in a flooded grove away from the river**, to a croc that had grown up inside the perimeter; Keo was beside her and his projection did not register. Nobody crosses the river; it runs along one side of the Enclave. `plan/milieu-brief.md` §4 |
| `yara.water.depth` | The key is retired with the claim it carried; `@WF-yara.place: flooded-grove` replaces it. |
| `two centuries of cooking fires` | **The kiva's fire is the Council's, lit occasionally when it sits.** Daily cooking is at ground-level cook pits among the nest trees; there are no ovens and no fire in the nests. `plan/milieu-brief.md` §4 |
| `telepath` | **This is not a culture of telepaths.** The proximity sense is not to be extended. |
| `air-bladder` | **The Repository door is a limestone slab hung on an archaea-soaked fiber cord over a greased hardwood saddle, balanced by a net of stones.** A pull lifts it; it creaks, it does not hiss. Nothing in the Enclave is pneumatic. `plan/milieu-brief.md` §6 |
| `escaping pressure` | The same ruling: **cord, saddle and stones**, never air. |
| `gel on exposed skin` | **Nobody wears the septic musk to pass the tangle.** It goes on a perimeter, on the night fence, and on Teva's spike tip; skin only at the Day 8 crossing. `plan/body-and-resources.md` §0 |
| `septic gel` | **It is septic musk, or the musk**: the same tyrannosaur-and-sepsis smell the nozzles weep along the tangle, carried in a stoppered pot. *Gel* is the wrong word for it; the Vitarium's sequencing keys are the only gels. `plan/body-and-resources.md` §0 |
| `Days 3–14, constantly` | **Teva's magnetic sense matters at four named moments on the walk, each with a reason** — rebuilding the D3.2 run, finding the narrows, the suits failing, and offshore — and the book does not dwell on it between: her sense holds the heading and the suits count the distance. `[-]` After the walk it can hold a heading again, as on the flight home at D19.3 (`kb/worldbuilding/the-wig.md`). `plan/tech-rules.md` |
| `the hood` | **The suit's headgear is a helmet, and it is only ever called that.** A stiff strut-reinforced helmet over the skull and down to shield the neck, open face, no faceplate. *Hood* reads as cloth, and the prose was using both words for one thing. `kb/worldbuilding/safety-suits.md` |
| `his hood` | The same ruling: **helmet**, never hood. |
| `her hood` | The same ruling: **helmet**, never hood. |
| `raised hood` | The same ruling: **helmet**, never hood. |
| `cord bow` | **Fire is started with the kindler**, the chemical fire starter they carry from home. Nobody carries a bow or makes fire by friction; these are not primitives, and few in the Enclave ever go outside. `plan/body-and-resources.md` §2b |
| `hearth board` | The same ruling: **the kindler**, never friction. |
| `coal from the kindler` | **The kindler is a resin paste and nothing else**: a pinch worked into tinder catches. It carries no coal. `plan/body-and-resources.md` §2b |
| `bioelectric` | **The suits do not sense an animal's electric field.** Air insulates, and electroreception works only in water at centimeters. They sense chemistry, vibration and body heat. `kb/worldbuilding/safety-suits.md` |
| `her forelegs` | **Noli is a bipedal sicklefoot**: she stands and runs on her hind legs, and her forearms carry wing feathers. Asleep she tucks her snout under one feathered arm; resting she folds her legs under her. `plan/milieu-brief.md` §9 |
| `kills first, by dehydration` | **The mash is a settled premise**: the stone-cycad's poison is released only by gut bacteria, onset about fifteen hours <!-- @WF-mash.onset: 15h --> for everyone, dose sets severity, no liver phase, and the vomiting is not what kills. A review checks scenes against its listed assumptions and never reopens it. `plan/milieu-brief.md` §4 |
| `nobody works out` | **They have leached cycad all their lives**: when Teva goes down, all three know at once that the short leach did it. `plan/milieu-brief.md` §4 |
| `queasy all day` | **Keo and Benal fall sick around nightfall on Day 13**, fifteen hours <!-- @WF-mash.onset: 15h --> after their dawn meal, less than she is and never down. `plan/milieu-brief.md` §4 |
| `febrile — infection` | **Keo's fever on Nights 11 and 12 is his profound healing running hot, never infection**: the cut stops bleeding within the hour, draws together overnight, and is closed but tender by Day 13. `plan/body-and-resources.md` §1 |
| `osmotic disaster` | **Salt does not kill the suits' living film.** What ends the suits on Days 14–16 is starvation, unfed since Day 6, and battering. `plan/body-and-resources.md` §3b |
| `parked in the sun` | **The wig does not charge on sunlight.** Its founder-grown power membrane is long dead; it flies on nickel-iron cells charged from the station's radioisotope generators, two to three days <!-- @WF-wig.charge.days: 2-3 --> for a full charge, begun by Keo at D16.4. `kb/worldbuilding/the-wig.md` §2 |
| `solar-recharging` | The same ruling: the wig recharges from the generators at Genesis, and at the Enclave only once the Vitarium grows it a new membrane. `kb/worldbuilding/the-wig.md` §7b |
| `charges on sunlight` | The same ruling: **the generators**, never sunlight, until a new membrane is grown. `kb/worldbuilding/the-wig.md` §2 |
| `solar skin` | **Neither Genesis nor the wig runs on solar skin.** The station's power is radioisotope generators and its solar arrays are dead; the wig's membrane is dead. `plan/milieu-brief.md` §3; `kb/worldbuilding/the-wig.md` §2 |
| `crack in its seaward face` | **The First Walk's boats were carried up a sand slope at the rock's end onto a ledge under an overhang on its landward face**, four or five meters <!-- @WF-firstwalk.ledge.height: 4-5m --> above the beach, and weighted with stones; drift sand half buries the floats. The trio lift off the stones, scoop out the sand, slide the raft down the slope and drag it round the rock's end to the water. Nothing is wedged or jammed in a crack. `plan/milieu-brief.md` §3 |
| `crack in the seaward face` | The same ruling: **a ledge under an overhang on the landward face**, never a crack. |
| `not one kilometer more` | **The training system claims about 120 km on a full charge, worked out from the cells' rating as if they were new; the 206-year-old cells hold less.** They lift at about 90%, believing they have about 108 km for a flight of about 88, and reach the river with almost nothing left. The wig's figures are approximations, never a crisp exact fit. `kb/worldbuilding/the-wig.md` §2 |
| `dead suit` | **The suits are starving and damaged, not dead**: gray, flaking film, no glow, no color-matching, no cooling, and nobody knows whether they can be brought all the way back. They still give passive protection, the plating and the foam. The failsafe reads the inside of the suit, so a starving suit on a living wearer never dissolves. `kb/worldbuilding/safety-suits.md`; `plan/body-and-resources.md` §3b |
| `dead gray skin` | The same ruling: **starved**, never dead. |
| `line struck through` | **The flash mark is a ring with a gap in it, and a line from one side of the gap across to the far side**: a drawing of a jump, which Benal reads as one at D17.2. <!-- @WF-flash.symbol: broken-ring-and-chord --> `plan/foreshadow-and-motif.md` R14 |
| `proves the Branchers are right` | **Benal proves that paradox is impossible: pinned history.** Neither faction is right; both are half right. `kb/worldbuilding/benals-equation.md`, *pinned history* |
| `comes back to this time` | **Cecilia never comes forward to the Enclave's time**, which she never lived; Benal meets her at −953 and she goes home by year 22. `plan/sequels.md` |
| `return anchor` | **Benal's two unknowns are the drift factor and the return divisor** (Q-Z27S): $f_{drift}$, which multiplies the time line and which the Watch's moon table measures, and $R$, under the stroke, which goes to zero for anyone born here. *The anchor* names the drift problem at D2.2, so the divisor may not borrow it. `kb/worldbuilding/benals-equation.md` |
| `sheet of metal` | **No simile reaches outside what the POV character has lived with**, and these teens have never seen sheet metal: the Enclave works wood, ceramic, fiber, stone and living things. The Day 7 river is flat and blinding in the glare. `prompts/draft-script-first.md`; `prompts/trim-and-truth.md` |
| `the Organs` | **The Watch's first field is Dead Man's Journey** (Q-P5GZ), the English of the Jornada del Muerto on the White Sands range; *the Organs* read as guts. Trinity stays. `plan/milieu-brief.md` §5 |
| `sea side` | **Every side of an island faces the sea.** Genesis's sides are north and south, or the homeward side, the one facing where the trio came from; nothing tells them the north is open water rather than more islands. `plan/milieu-brief.md` §3 |
| `seaward brow` | The same ruling: **the north brow**. |
| `seaward face` | The same ruling: **the north face**. |
| `somebody goes home` | **Home, for anyone born in the Enclave, is the Enclave.** Nobody there thinks of the founders' century as home or wants to go to it. What the colony believes is that the founders' work will somehow be sent forward to save billions; at D19.7 Benal tells them it can only be carried, and only the founders ever could. Only the founders' own time is *their* home (D17.2). `content/D2.6.md`; `content/D19.7.md` |
| `ever going home` | The same ruling: the colony never expected to go anywhere. |
| `somebody could go home` | The same ruling: Benal's lifelong hope was to send the founders' work forward. |
| `weekly balm` | **The custodians' weekly ritual is a sealing: they renew a wax seal over the Repository wrappings because the Repository is underground and damp gets in.** Dry, the archaea sleep; wetting is the only thing that wakes them, on the wrappings as on the spikes. *Balm* is only the funeral balm of the returning. `plan/milieu-brief.md` §6 |
| `nutrient balm` | The same ruling: a wax **seal**, never a nutrient. |
| `nutrient-balm` | The same ruling: a wax **seal**, never a nutrient. |
| `nobody balmed` | The same ruling: **sealed**, never balmed. |
| `week's balm` | The same ruling: **a week's sealing**. |

**Retired scene addresses.** Scene ids are **`D<day>.<n>`** <!-- @WF-scene.id.scheme: Dday.n --> and always have been since the renumber. The outline-unit form is dead, and the suite fails on any of these appearing in a tracked file: `1.1`, `1.2`, `2.1`, `2.2`, `2.3`, `2.4`, `2.5`, `3.1`, `3.2`, `3.3`, `3.4`, `4.1`, `4.2`, `4.3`, `5.1`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`, `6.6`, `7.1`, `7.2`, `7.3`, `8.1`, `8.2`, `8.3`, `8.4`, `9.1`, `9.2`, `9.3`, `9.4`, `10.1`, `11.1`, `12.1`, `13.1`, `14.1`, `15.1`. `no_legacy_addresses` reads that list from this sentence. **It is listed rather than described because a range would be wrong** — `11.2` and `2.8` look like addresses and are a sentence-length mean and a percentage, and a check that flagged them would be crying wolf about the two most common kinds of number in this corpus. Four of these kept their digits across the move, so `2.3` became `D2.3`: a stale one does not read as broken, it reads as almost right, which is why the prohibition is permanent rather than a one-off sweep.

**Three exemptions, and they are narrow.** `AGENTS.md` itself, since the table has to name what it forbids. `content/superseded/` and `content/rejected/`, because those are the record of what was actually drafted and editing them destroys the evidence they are kept for. And **any single line carrying the token `[retired]`**, which is how a file cites a retired claim in order to correct it — the escape is per line and visible in a grep, so nobody can quietly exempt a paragraph.

**Adding to this table is part of applying a ruling, not a follow-up to it.** A ruling that retires a phrase and does not land here will be re-made.

## 6. Standing hazards, learned the expensive way

**Preferences inflate into laws.** Something Daniel said once in passing comes back as *never*, *not one, not ever*, *one per act*. The content is usually fine and the modality is invented — and a model obeys grammar, so a quota gets spent against like a budget. The test: does the rule cite something? His critique, a measurement against his own novels, a physical fact? If yes it keeps its force. If not it is a guideline, and should read like one.

```rule
id:       categorical-cites-something
shape:    membership
every:    line in `plan/`, `prompts/`, `process/`, `kb/worldbuilding/` or `AGENTS.md` saying never, always, must not, not one or do not
has:      a citation on the same line — a file and section, a `@WF-` claim, or `[retired]`
evidence: this section's own test, that a rule keeps its force only if it cites a ruling, a measurement or a physical fact; and the defect it guards against, a categorical rule obeyed past the point where it was right because nothing under it said why
check:    categorical_uncited
status:   ratified 2026-10-07
```

**Summary files generate contradictions and nothing else.** Six have been deleted. The clearest case opened by conceding that it loses every disagreement with the file it summarized. A file that restates another file will drift from it, and then a drafter picks whichever it read last. Point at the authority instead.

**The corpus is full of decisions nobody made.** Yesterday's rewrites bundled real decisions of his with large numbers of unrequested changes, and the real decisions made the commits look legitimate. Examples found in one day: an exact population replacing a deliberate vagueness, a calendar arguing against a season pivot and then scheduling one three times <!-- @WF-season.pivot: none -->, a character's dead sibling changing cause of death.

**The novel is strict third-person limited, and that constrains what a scene can pay.** <!-- @WF-pov: third-limited --> The reader receives exactly what the POV character receives. Irony works by the POV character *misreading shared information*, never by the reader getting extra information. A planning layer that assigns the reader a payment a POV cannot deliver is a defect — one did, at scene D1.1, and it took Daniel to notice.

**Read the whole file before matching a neighbor.** Two artifacts can share a naming pattern and be different kinds of thing, and most of what looks like convention here is a previous session's arbitrary choice.
