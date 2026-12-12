story-architect-skill

A SKILL.md that makes an AI craft the exact story you envision for games, films, shorts, reels and animations: researched, runtime-budgeted, and built around the feeling you want the audience to have.

Most story prompts jump straight to writing. This skill forces the agent to work like a professional story writer, in five phases it cannot skip. Each phase produces a file, and the next phase can't start without it.

The five phases
#	Phase	What happens	Artifact
1	Vision Lock	Medium, runtime/playtime, audience, tone, reference works, and a "Feeling Contract"	01-vision.md
2	Research & Teardown	Genre conventions, 3-5 comparable works broken down, world facts, medium-specific craft	02-research.md
3	Architecture & Runtime Budget	Premise, theme, characters, world rules, structure, beat table that must sum to your target length	03-architecture.md
4	Emotional Design	Emotion curve per beat, hooks, setup/payoff ledger, signature moments, ending	04-emotion-map.md
5	Draft, Stress-Test, Deliver	Write the story, then run nine checks (runtime, payoffs, cut test, clichés...)	05-draft.md, 05-qa.md

Short pieces get short artifacts, but every size runs all five phases.

Install

Claude Code

bash
git clone https://github.com/Ultimatecheatcode/story-architect-skill.git
cp -r story-architect-skill/story-architect ~/.claude/skills/

Restart the session. For one project only, copy it to .claude/skills/ inside that project.

Claude.ai Zip the story-architect folder and upload it under Settings > Capabilities > Skills (menu names may change).

Other agents that support SKILL.md (Codex, Cursor, Gemini CLI and others) Copy the story-architect folder into that tool's skills directory. Check its docs for the exact path.

Any AI without skill support (ChatGPT, Gemini, local models) Paste the contents of story-architect/SKILL.md into the system prompt, custom instructions or project instructions. Then ask for a story. It works as a plain prompt, just without automatic triggering.

Use

Ask for a story the normal way:

Write a story for a 12-minute horror short set in an abandoned church. The audience should leave feeling uneasy, not scared.

I need the main story for a 6-hour indie game about a lighthouse keeper.

The agent will announce the five phases, ask you what it can't infer, and stop for your approval at the gates.

What it needs
Web search makes Phase 2 much stronger. Without it, the research dossier is labeled unverified.
A filesystem lets it save story-bible/ files. Without one, it writes each artifact inline in the chat.
Honest limits
It does not guarantee a great story. It guarantees a designed one: researched, budgeted and checked.
Runtime ratios (pages per minute, words per second) are starting points. The skill tells the agent to calibrate them against the comparable works it researches.
Quality depends on the model and on how clearly you describe the feeling you want.
Examples

Contributing

Issues and pull requests are welcome, especially for genre-specific beat sheets, game-narrative patterns and failure cases where the skill still produced something generic.

License

MIT
