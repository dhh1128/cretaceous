---
approval: unapproved
---

# Cretaceous

**Cretaceous** is a YA survival thriller, 70–100k words, aimed at a tenth-grade reading level and planned as the first book of a trilogy. Near-future humanity discovers time travel and an unstoppable pandemic at almost the same moment, and sends some two hundred and seventy-five scientists, soldiers and specialists sixty-six million years <!-- @WF-transit.depth: 66Mya --> back to the Yucatán — to the exact spot the Chicxulub impactor will land, on the logic that whatever they build there will be erased, so nothing they do can leave a trace. Their charge is to solve the disease, learn to travel forward, and carry the answer home. The transit went wrong. Two hundred and six years <!-- @WF-transit.elapsed: 206y --> later their descendants are a colony of nine hundred-odd people living in tree platforms and a limestone cave, holding a mission they have half forgotten, and the two things they no longer know are that **the genetic upgrades they give their children are the cure**, and that the asteroid is about two decades out rather than centuries.

The story runs nineteen days <!-- @WF-story.span: 19d -->. A child dies in the Vitarium because the last Master Keeper has dementia and the synthesis protocol is dying inside her head; the Council debates and does nothing; and three teenagers — Keo, Teva and Benal, with a small feathered predator named Noli — steal two environmental suits and walk eighty kilometers <!-- @WF-route.overland: 80km --> to the original arrival site to find the complete protocols. They get there. It costs them Noli, most of their gear, and nearly Teva. What they find is the truth about their own society, which is not the lie they expect: the corruption was drift rather than deceit, and only the original colonists could ever have gone home. The book is told in rotating third-person limited across the three of them, with an epigraph channel of twenty-first-century documents the characters cannot see — which is where most of the dramatic irony lives, and where the future dies on a schedule while three children walk through a swamp.

**The project is mid-reconstruction and that governs how to work in it.** There are roughly 10,600 words of drafted prose in `content/superseded/`, and they are **not canon and not a style exemplar** — they are edited AI output that measures nothing like Daniel's own novels, and their worldbuilding has been harvested into the planning layers. Most of those layers were written in a single day, 2026-09-10, by an AI session, and are being approved one file at a time. The governing rule, in Daniel's words: *"Commits aren't evidence of my work, because commits have been made by AI. What is evidence of me is a question that you directly ask me, that I directly approve."* Every commit here is authored by Daniel and most of the content in them is not his. **A citation to a canon file therefore proves nothing about whether something was ever decided** — one file spent a day asserting the colony was telepathic `[retired]` because a drafting model wrote an atmospheric sentence in a scene and a later pass promoted it to a rule. Check a file's own frontmatter before building on anything, and when the world does not supply something a scene needs, ask rather than invent.

---

## Where to start

**A new session should read `process/scene-build-runbook.md` first.** It is the procedure for building one scene with the whole apparatus running, and `process/methodology-theory.md` is the reasoning behind it — the claims, their evidence, and the failures that cost real work. Both are recent.

## The files

### `plan/` — the novel's design

**Approval state is not listed here.** It lives in each file's frontmatter and nowhere else, because a second copy of it drifts — this table carried one, and it was wrong about five files. `python3 tools/report.py` prints the live state.

| file | what it is |
|---|---|
| `outline.md` | the fifteen-beat structure, with rationale, and the sequel arcs |
| `milieu-brief.md` | the world: premise, mission status, the Enclave, technology, upgrades, the crisis, the cast's facts |
| `journey-calendar.md` | nineteen days <!-- @WF-story.span: 19d -->, distances, and the weather score. **The authority for every day, distance and weather register in the corpus** |
| `body-and-resources.md` | food, water, injury, fatigue, pace — the physical continuity chain |
| `milieu-allocation.md` | biome, species and sensory budget, one showcase per thing |
| `humor-plan.md` | comic registers, placement, and the charm deficit |
| `scene-list.md` | the scenes. **Needs rewriting** — 38 against the count `pacing-and-stakes.md` proposes, Acts 2 and 3 still in the old format, five days of the journey unscened and three more at a single scene |
| `pacing-and-stakes.md` | scene count, the three size bands, the four stake ladders. **The gate** — the scene list cannot be rebuilt until it is settled |
| `knowledge-ledger.md` | who knows what when, in three columns; the irony allocation; the epigraph suite. Its payment assignments name scene numbers and must wait for the new list |
| `character-arcs.md` | the three arcs, the losses, the dyads |
| `voice-sheets.md` | per-character idiolect, and what each does not say, and until when |
| `foreshadow-and-motif.md` | plants paired with payoffs, signal levels, motif budgets |
| `tech-rules.md` | every capability audited for where its rule is taught and where it is exploited |
| `minor-characters.md` | everyone but the three; four `[provisional]` names |
| `sequels.md` | the shape of books 2 and 3, and what book 1 has to protect for them |
| `titles-and-cover-art.md` | the series and book titles, the systems declined and why, and the three-cover house style |
| `back-cover-blurb.md` | the back-cover copy for *Drift* |

### `prompts/` — what you hand a model

`style-canon.md` (verbatim passages from Daniel's two novels — the voice target, and the primary instrument), `writing-style.md` (the prose rules), `ai-tells-blacklist.md` (defects found in real generated drafts, in Daniel's own words — run as a gate before he sees anything), plus three role prompts: `logic-checker.md`, `repetition-hawk.md`, `word-choice-expert.md`.

### `kb/` — reference

`worldbuilding/` holds invented canon that needed its own file: `safety-suits.md`, `the-wig.md`, `lingo.md` (a **closed** list of drifted words — coining new ones is a defect), `names.md`, `benals-equation.md`, and `the-second-jump.md` — the deep backstory, most of which book 1 never shows and all of which book 1 must stay consistent with. `research/` holds real-world reference: `geo-flora-fauna.md`, `predator-vision.md`, and an image.

### `content/` — prose

`epigraphs.md` holds the thirteen archival fragments. `superseded/` is the ten drafted Act 1 scenes, retained for reference only. `rejected/` is labeled failures, kept because they are useful negatives, each carrying a line saying why it was rejected. **No approved prose exists yet** — the novel has not been written.

### `build/` — the book as files

`bash build/build.sh` writes the KDP set to `.ignored/drift.{epub,docx,pdf}`: the epub is the Kindle upload, the pdf a 6×9in paperback interior. `--beta` writes `drift-beta.*` instead, with a not-for-distribution page naming the draft tag. Neither carries scene ids. Both carry the interior illustrations listed in `build/illustrations.txt`, each on a page of its own just before its scene, from grayscale JPEGs written to `.ignored/art/`; the masters in `art/` are never touched. Adapted from `~/code/me/viking/build` on kelun; PDFs need `brew install tectonic`. `uv run --with pillow python3 build/cover-template.py [pages]` draws the KDP full-wrap cover template (cream paper, 600 DPI) to `~/Downloads/drift/`.

### `publish/` — what goes to KDP

The files for the seventh-draft edition, with the interior illustrations: `drift.epub` (Kindle interior), `drift-cover-kindle.jpg` (1562×2500), `drift-interior.pdf` (6×9in paperback, 293 pages) and `drift-cover-paperback.pdf` (full wrap for a 294-page spine, 12.985×9.25in, cream paper). The two interiors are copies of `bash build/build.sh` output; the covers are Daniel's, made from his retouched wraparound art, `art/cover.png`.

### `art/` — illustrations

Finished illustrations, as the master files, named by scene id and a word: `D4.2-moths.png`. `cover.png` is the wraparound cover art without its lettering; the lettered covers are in `publish/`. A layered file, where there is one, sits beside its PNG: `D19.4-wig-layout.xcf` is the GIMP composite the final D19.4 piece was redrawn from. Full color for the novel's web site and ink and wash for the book's interior, in one folder. `art/refs/` holds building blocks rather than finished pieces: reference images for characters and props (`omya.png`, `noli-1.png`, `noli-2.png`, `tooth-knife.png`, `nest.png`, `wig-front.png`, `wig-rear.png`), named by subject. The full character builds live in openart. The working list of candidates, the house style and the prompts are untracked notes in `.ignored/` until they settle.

### `.ignored/` — working documents, untracked

Analyses that outlive a session but are not canon: the authorization audit, the milieu-brief and character-arcs comparisons against the versions Daniel approved, and the register of open questions.

## Open work, in order

**The current plan, agreed 2026-10-06:** finish Act 1 in reading order. Map the five unmapped Act 1 scenes (D2.5, D2.7, D2.8, D2.9, D3.1), then draft every Act 1 scene in order, reviewing each Act 1 epigraph (EP1–EP5) as the reading reaches it. Two scenes are drafted and usable: `content/D1.1.md` and `content/D2.3.md`.

**Folded in when Act 1 touches them, and not before:** the chapter form (`plan/pacing-and-stakes.md` §3), decided once the first scenes are drafted; a triage of `plan/open-questions.md` for anything Act 1 needs.

**Parked until a scene needs them:** wholesale approval of `plan/scene-list.md`, `plan/knowledge-ledger.md` and `plan/pacing-and-stakes.md`. The mapping process approves their Act 1 parts piecemeal — each scene entry and each ledger row a scene pays passes through a map and a ledger Daniel rules on. `plan/sequels.md`, `kb/worldbuilding/the-second-jump.md` and `plan/titles-and-cover-art.md` bear on nothing in Act 1.

**How a scene is built:** `process/scene-build-runbook.md`. **What to map next:** `python3 tools/demands.py`. **What a scene owes:** `python3 tools/obligations.py D2.5`.

**The four units, and there is no fifth:** **Act** (three); **Chapter** (the reader-facing unit, one or two scenes); **Scene** (one POV, one place, one continuous stretch of time, numbered **`D<day>.<n>`** <!-- @WF-scene.id.scheme: Dday.n -->); **Move** (one action by one party inside a scene, what the maps enumerate). The fifteen-unit structure in `plan/outline.md` is Blake Snyder's *Save the Cat!* template, applied on 2025-11-02 without being asked for; it is an analysis note, not the organizing principle.
