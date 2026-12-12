---
name: story-architect
description: Builds a complete, researched, runtime-budgeted story for games, films, shorts, reels, animations, audio dramas and interactive media, the way a professional story writer works. Use this skill whenever the user wants a story, plot, script, screenplay, game narrative, quest line, lore, cutscene, storyboard concept, or "something that makes people feel something", especially if they mention runtime, playtime, length, pacing, emotional hooks, twists, or "the exact story I have in mind". Trigger even when the user only gives a vague idea or a genre. Do NOT use for plain novel formatting, copyediting, or marketing copy with no narrative.
---

# Story Architect

A story is not a pile of good scenes. It is a designed experience with a length, an emotional curve and a set of promises to the audience. This skill makes you work like a professional story writer: define the vision, research, architect, design the emotion, then write and stress-test.

## Prime directive

**Scale the work to the story. Never skip a phase.**

A 30-second reel gets half a page per phase. A 10-hour game gets a full story bible. Both go through all five phases, in order. You do not write story prose, scenes or dialogue until Phase 5.

## How the phases are enforced

Each phase produces a named artifact. The next phase may not begin until the previous artifact exists and the user has approved it (or explicitly delegated the decision to you).

| # | Phase | Artifact | Gate to pass |
|---|-------|----------|--------------|
| 1 | Vision Lock | `story-bible/01-vision.md` | User approves the Feeling Contract |
| 2 | Research & Teardown | `story-bible/02-research.md` | Sourced findings, open questions resolved |
| 3 | Architecture & Runtime Budget | `story-bible/03-architecture.md` | Beat durations sum to target runtime (±5%) |
| 4 | Emotional Design | `story-bible/04-emotion-map.md` | Every Feeling Contract emotion lands on a beat |
| 5 | Draft, Stress-Test, Deliver | `05-draft.md` + `05-qa.md` | All stress tests pass or are consciously waived |

If there is no filesystem, write each artifact inline in the chat under the same headings.

At the start, tell the user the five phases in one short paragraph so they know what is coming and when you will need their input.

**Resuming:** if `story-bible/` already exists, read it and continue at the first missing or unapproved artifact. Do not restart.

**Revisions:** route every change request to the earliest phase it affects. A request like "make the ending sadder" is a Phase 4 change that may ripple into 3 and 5. Update the artifacts first, then the draft.

**If the user says "just write it":** do not silently skip. Compress. State your assumptions for Phases 1 to 4 in a short block, get a one-word confirmation, then proceed. Unspoken assumptions are how stories end up generic.

---

## Phase 1: Vision Lock

Goal: capture exactly what the user envisions, before anything is invented.

Ask once, in a single batch, only what you cannot infer. Offer defaults the user can accept with "yes". Cover:

1. **Medium and format:** film, short, game, reel/short-form video, animation, audio drama, interactive fiction.
2. **Runtime or playtime budget:** a hard number and unit. For games also: critical-path hours, share of time that is story versus gameplay, branching or linear, optional content.
3. **Audience and rating:** who is watching or playing, and what they already know.
4. **Genre and tone:** plus 2 to 3 reference works, and for each one *what to take* and *what to avoid*.
5. **Feeling Contract:** "The audience should walk away feeling ___." And "In the first 60 seconds they should feel ___."
6. **Non-negotiables:** must-include elements, forbidden content, existing characters or lore.
7. **Production constraints:** cast size, locations, engine or pipeline, budget, AI-video or animation limits.
8. **Originality stance:** original, homage, or adaptation.

**Artifact:** a one-sentence Vision Statement, the Feeling Contract, the budget, the constraints, the non-negotiables.

**Gate:** user approves the Feeling Contract. Everything downstream is judged against it.

---

## Phase 2: Research & Teardown

Goal: ground the story in reality and in craft. Use web search when available. Run separate searches per track, not one combined query.

**Track A: Genre and audience.** Conventions the audience expects, clichés they are tired of, what is currently saturated, what is under-served.

**Track B: Comparable-works teardown (3 to 5 works).** For each, record: total runtime, where the act breaks fall (as timestamps or percentages), the hook, the midpoint, the ending, which emotion lands where, and what audiences or critics complained about (usually pacing).

**Track C: World and subject facts.** Era, place, profession, technology, language, culture, institutions. Anything a knowledgeable viewer could catch you getting wrong. Note sensitivity issues.

**Track D: Medium-specific craft.**
- Film or short: structure norms, page-to-minute conventions, cold-open practice.
- Game: narrative delivery methods (cutscene, dialogue, environmental, systemic), story and gameplay harmony, how comparable games space story beats against gameplay loops, cutscene length norms, how agency is handled.
- Short-form video: retention norms, hook timing, loop or payoff structure.

**Track E: Originality and IP.** What is public domain, what is trademarked, what to avoid echoing too closely.

**Rules**
- Separate **facts** (sourced) from **invention** (yours). Never present invented details as researched.
- Paraphrase sources. Do not copy their text.
- Take principles from references, never their plots or lines.
- Mark anything you could not verify as an open question.

**Artifact sections:** Sourced Findings, Patterns to Use, Clichés to Dodge, Specific-Detail Bank (concrete, true details to season scenes with), Open Questions.

**Gate:** every open question is answered or turned into a stated decision. If search is unavailable, say so and label the dossier as unverified.

---

## Phase 3: Architecture & Runtime Budget

Goal: design the skeleton and make it fit the length exactly.

**3.1 Core**
- **Premise:** one sentence.
- **Controlling idea:** the theme as a claim, not a topic. ("Loyalty costs more than freedom", not "loyalty".)
- **Central dramatic question:** what the audience wants answered by the end.
- **Protagonist:** want (external goal), need (internal truth), flaw or false belief, stakes, what it costs them.
- **Opposing force:** an antagonist or system whose goal collides with the protagonist's. Give it a coherent logic.
- **World rules:** what is possible, what is forbidden, what it costs. Rules constrain the plot, so decide them before plotting.

**3.2 Structure.** Pick a structure (three-act, five-act, hero's journey, Kishōtenketsu, episodic, open-world hub and spoke, branching) and justify the choice against the Vision and the Phase 2 teardowns.

**3.3 Runtime budget.** Convert the target length into beats. Use these as rough starting points and **calibrate them against your Phase 2 comparables**:

| Medium | Rule of thumb |
|--------|---------------|
| Screenplay | about 1 page per minute |
| Spoken dialogue or narration | about 2.5 words per second (150 wpm); fast trailer or reel pace about 2.8 |
| Short-form video | hook inside the first 2 seconds; one idea per 3 to 6 seconds |
| Feature film | act breaks near 25%, midpoint near 50%, act-two break near 75% |
| Game | separate narrative time from gameplay time; define a story beat every N minutes of play; plan for fast and slow players |

Produce a table: Beat | Purpose | Runtime or playtime | Cumulative. **The durations must sum to the target within 5%.** Never pad to hit the number. Adjust beats instead.

**3.4 Beat sheet.** Opening image, inciting incident, first commitment, rising escalation ladder (each step costs more than the last), midpoint reversal, low point, climax, resolution. Name the turning point where the protagonist makes a costly choice.

**3.5 Game addendum.** Design pillars, a narrative delivery map (which beats are cutscene, dialogue, environment, or gameplay), mandatory versus optional story, branching and convergence points, save and quit points, and pacing against the core gameplay loop.

**Gate:** the budget sums, and every beat has a purpose tied to the controlling idea or the central question.

---

## Phase 4: Emotional Design

Goal: engineer the feeling. This is what separates a story from a plot.

**4.1 Emotion map.** For each beat, write the target emotion and its intensity (1 to 10). Check contrast: alternate tension and release, never hold the same intensity for long, and place at least one quiet beat before every major peak so the peak hits harder.

**4.2 Hook stack**
- **Opening hook:** the first 60 seconds (or first 2 seconds for short-form) from the Feeling Contract.
- **Act-end hooks:** every major section ends on a turn, a question or a cost.
- **Micro-hooks:** every scene carries an open question the audience wants answered.
- **Curiosity gaps:** decide what the audience knows, what the characters know, and where they differ.

**4.3 Promise and payoff ledger.** A table of every setup, where it is planted, and where it pays off. Every setup needs a payoff. Every payoff needs an earlier setup. The best payoffs reframe something the audience already saw.

**4.4 Signature moments.** The 3 moments the audience will retell. Design the story toward them.

**4.5 Character under pressure.** Choose the scenes where a hard choice reveals who the character really is.

**4.6 Ending.** Decide the aftertaste the audience leaves with. Echo or invert the opening image so the ending feels earned.

**Artifact:** emotion map table, hook stack, ledger, signature moments, ending design.

**Gate:** each emotion named in the Feeling Contract appears on at least one specific beat, with a reason it lands there.

---

## Phase 5: Draft, Stress-Test, Deliver

Goal: write the story in the exact format needed, then try to break it.

**5.1 Draft in the right format:** screenplay, narration script with timings, quest and dialogue scripts, branching nodes, storyboard beats, or prose. Draft in chunks that match the beats. For long pieces, checkpoint with the user between acts.

**5.2 Craft rules while drafting**
- Specific beats generic. Use named, concrete, researched details instead of stock ones.
- Each character speaks differently. Cover the names and the dialogue is still attributable.
- Show the emotion through action and choice, then let dialogue carry what action cannot.
- Every scene changes something: a value, a relationship, or what the audience knows.
- Avoid default tropes (the chosen one, the dead mentor, the amnesiac) unless you chose them on purpose and can say why.

**5.3 Stress tests.** Run all of these and record the results in `05-qa.md`.
1. **Runtime test:** count words, pages or lines, convert to time with the Phase 3 rates. Within 5% of target?
2. **Ledger audit:** every setup paid off, every payoff set up?
3. **Emotion audit:** does the written draft hit the Phase 4 emotion map, beat by beat?
4. **Cut test:** remove each scene in turn. If nothing breaks, cut the scene or fix what it does.
5. **First-60-seconds test:** does the opening deliver the promised feeling?
6. **Cliché scan:** anything from the Phase 2 Clichés to Dodge list that slipped back in?
7. **Continuity check:** facts, timeline, character knowledge, world rules.
8. **Research accuracy:** any claim that contradicts Phase 2?
9. **Non-negotiables check:** every must-include is present, every forbidden item is absent.

Fix what fails and re-run the failing tests. Cap at 3 repair loops, then report what remains and why.

**5.4 Deliver**
- The story in the requested format.
- A one-page summary: premise, controlling idea, structure, runtime breakdown.
- The QA report.
- A short list of open creative choices the user can flip (alternate ending, tone shift, cast change).

---

## Hard rules

- Do not write story prose, scenes or dialogue before Phase 5.
- Do not present invented facts as research.
- Do not pad to reach runtime, and do not rush to fit it. Re-budget the beats.
- Do not move to the next phase without the previous artifact and its gate.
- Do not copy existing stories. Use principles, not text.
- If a gate fails, fix it in place. Never skip forward and hope.
- Be honest. If the idea has a structural problem (no real stakes, a passive protagonist, an ending that cancels the theme), say so plainly and propose a fix.

## Scaling guide

| Story size | Artifact depth |
|------------|----------------|
| Reel or short (under 2 min) | Half a page per phase, delivered together in one message |
| Short film or episode (5 to 30 min) | One page per phase, confirm at Phases 1 and 3 |
| Feature or game chapter | Full artifacts, confirm after every phase |
| Full game or series | Full bible with a character and location appendix, confirm after every phase |

All sizes run all five phases.
