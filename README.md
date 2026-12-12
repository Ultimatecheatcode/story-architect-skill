Story Architect: an AI skill for writing game, film and short-form stories

Story Architect is a SKILL.md that teaches an AI agent to build a story the way a professional story writer does: define the vision, research, design the structure around a fixed runtime, engineer the emotion, and only then write. It works for games, films, short films, reels and shorts, animations, audio dramas and interactive fiction.

Most story prompts say "write me a story about X" and get a generic result. This skill puts five gated phases between your idea and the first line of prose. Each phase writes a file, and the next phase can't begin until that file exists and you've approved it.

Table of contents
Why this exists
The five phases
Quick start
Install
Example prompts
What it produces
Runtime and playtime budgeting
How it differs from other story skills
Requirements
Limitations
FAQ
Contributing
License
Why this exists

A story for a game or a film is not just text. It has a fixed length, an intended emotional curve, and a set of promises made to the audience that have to be paid off. A story with no feeling is just events.

One-shot prompts fail in predictable ways:

The AI starts writing before it knows the length, so the pacing is wrong. The story is too short, or it pads.
It invents facts about the setting, profession or era instead of checking them.
It reaches for the most common tropes because nothing told it what to avoid.
Setups go unpaid, emotional beats land in the wrong order, and the ending doesn't echo the opening.

Story Architect fixes this by making the agent do the pre-writing work first and by checking the finished draft against the plan.

The five phases
#	Phase	What the agent does	Artifact
1	Vision Lock	Captures medium, runtime/playtime, audience, tone, reference works and a "Feeling Contract": what the audience should feel and when	01-vision.md
2	Research & Teardown	Researches genre conventions, breaks down 3 to 5 comparable works, checks world and subject facts, studies medium-specific craft	02-research.md
3	Architecture & Runtime Budget	Designs premise, theme, characters, world rules and structure, then fits a beat table to your exact runtime	03-architecture.md
4	Emotional Design	Maps the emotion beat by beat, designs hooks, tracks every setup and payoff, picks signature moments, designs the ending	04-emotion-map.md
5	Draft, Stress-Test, Deliver	Writes the story in your format, then runs nine checks and fixes failures before delivering	05-draft.md, 05-qa.md
Phase 1: Vision Lock

The agent asks, in one batch, only what it can't infer: format, length, audience, genre, tone, reference works (and what to take and avoid from each), non-negotiables, production constraints and whether this is original or an adaptation. The output is a one-sentence Vision Statement and the Feeling Contract, which every later phase is judged against.

Phase 2: Research & Teardown

Five research tracks: genre and audience, comparable works, world and subject facts, medium-specific craft, and originality/IP. Facts are kept separate from invention. Anything unverified becomes an open question that must be answered or turned into a stated decision.

Phase 3: Architecture & Runtime Budget

Premise, theme stated as a claim, central dramatic question, protagonist (want, need, flaw, stakes), an opposing force with its own logic, and world rules. Then a structure choice and a beat table whose durations must sum to the target runtime within 5%. Games get extra design work: narrative delivery map, branching and convergence, pacing against the gameplay loop.

Phase 4: Emotional Design

An emotion map with a target emotion and intensity per beat, a hook stack (opening hook, act-end hooks, scene-level micro-hooks), a promise and payoff ledger, three signature moments, character-under-pressure scenes and a designed ending.

Phase 5: Draft, Stress-Test, Deliver

The draft is written in the format you need. Then nine checks run: runtime, payoff ledger, emotion curve, cut test, first-60-seconds, cliché scan, continuity, research accuracy and non-negotiables. Failures are fixed and re-run, with a cap of three repair loops.

Quick start
Install the skill (see below).
Ask for a story and give the length and the feeling you want.
Answer the Phase 1 questions and approve the Feeling Contract.
Review each artifact as the agent produces it. Approve, or redirect.
Receive the finished story, a one-page summary and a QA report.

If you'd rather skip the questions, say "just write it". The agent will state its assumptions for Phases 1 to 4 and ask for a one-word confirmation, so you still get the full process.

Install
Claude Code
bash
git clone https://github.com/Ultimatecheatcode/story-architect-skill.git
cp -r story-architect-skill/story-architect ~/.claude/skills/

Restart the session. To install for one project only, copy the folder into .claude/skills/ inside that project.

Claude.ai

Zip the story-architect folder and upload it in the Skills section of Settings. Menu names may change over time.

Other agents that read SKILL.md

Tools such as Codex, Cursor and Gemini CLI have their own skills or rules folders. Copy the story-architect folder into the one your tool uses. Check its documentation for the exact path.

Any AI without skill support

For ChatGPT, Gemini, local models or any chat interface, paste the full contents of story-architect/SKILL.md into the system prompt, custom instructions or project instructions. It works as a long prompt. The difference is that it won't trigger automatically.

Example prompts

Short film

Write a 12-minute horror short set in an abandoned church. The audience should leave feeling uneasy, not scared. Two actors, one location.

Game narrative

I need the main story for a 6-hour indie game about a lighthouse keeper. About 30% of the time is story, the rest is exploration. Tone: lonely and warm.

Reel or short

A 45-second vertical comedy story with a twist ending. It has to hook in the first two seconds.

Animation

A 3-minute animated story for kids ages 6 to 8 about a robot that is afraid of the dark. Needs a gentle emotional peak at the 2-minute mark.

Quest line

Design a 5-quest side-story arc for an open-world fantasy RPG that pays off a mystery planted in the first quest.

What it produces
story-bible/
├── 01-vision.md          Vision Statement, Feeling Contract, budget, constraints
├── 02-research.md        Sourced findings, patterns, clichés to dodge, detail bank
├── 03-architecture.md    Premise, theme, characters, world rules, beat table
├── 04-emotion-map.md     Emotion curve, hooks, payoff ledger, signature moments
├── 05-draft.md           The story in your requested format
└── 05-qa.md              Results of the nine stress tests

Without a filesystem, the agent writes each artifact inline in the chat under the same headings.

Runtime and playtime budgeting

The skill turns your target length into a beat table and checks the finished draft against it. These ratios are starting points, and the agent is told to calibrate them against the comparable works it researches in Phase 2.

Medium	Rule of thumb
Screenplay	about 1 page per minute
Spoken dialogue or narration	about 2.5 words per second (150 wpm); fast trailer or reel pace about 2.8
Short-form video	hook inside the first 2 seconds; one idea per 3 to 6 seconds
Feature film	act breaks near 25%, midpoint near 50%, second break near 75%
Game	separate narrative time from gameplay time; define a story beat every N minutes of play; plan for fast and slow players
How it differs from other story skills

Other story skills tend to focus on one slice of the job: prose generation and manuscript formatting, continuity checking across chapters, screenplay formatting, or narrative-style marketing copy. Those are useful, and you can use them alongside this one.

Story Architect focuses on the design work that comes before the writing, for media with a fixed length: research that is actually sourced, a runtime budget that the draft is tested against, a per-beat emotion plan, and a gate system that stops the agent from skipping ahead.

Requirements
Web search makes Phase 2 much stronger. Without it, the research file is labeled unverified.
A filesystem lets the agent save the story-bible/ files. Without one, it works inline in the chat.
Limitations
It doesn't guarantee a great story. It guarantees a designed one: researched, budgeted and checked.
Output quality depends on the model and on how clearly you describe the feeling you want.
The runtime ratios are estimates. Real pacing depends on delivery, editing and gameplay.
The gates are enforced by the skill's instructions and the files it creates, not by code. A weak or distracted model can still cut corners. If it does, tell it which phase it skipped.
FAQ

Does it work with ChatGPT or other chat AIs? Yes, as a pasted prompt. Skill-aware tools load it automatically; others need you to paste it.

Can I change the phases? Yes. It's a single markdown file. Edit the phase sections to suit your workflow, but keep the gates, since they are what stops the agent from skipping ahead.

Does it work for adaptations of existing stories? It can structure an adaptation, but you are responsible for having the rights to the source material. The skill is designed to take principles from references, not copy their text.

Who owns the stories it produces? That depends on your AI provider's terms and your local law. This repository only provides the instructions.

Why is it so strict about skipping phases? Because skipping is where generic stories come from. Short pieces get short artifacts, but every size runs all five phases.

Contributing

Issues and pull requests are welcome. Useful contributions include:

Genre-specific beat sheets (horror, mystery, romance, sci-fi, comedy)
Game-narrative patterns (branching, open-world, environmental storytelling)
Short-form video pacing data
Example story-bible/ folders generated with the skill
Reports of cases where it still produced something generic
License

MIT. See LICENSE.
