# Claude skills we tested

The Claude Code skills and tools we installed and used while making the [@aidevradar](https://instagram.com/aidevradar) reels, each with a short verdict. **This repo holds no copies of them.** Every link goes to the author's own repo, so install from there and read its license.

Star counts are as of 2026-12-07. Before installing any skill, read its files: a skill is code and instructions that run with your permissions ([why](https://github.com/ZaibiMohammed/claude-code-tested-practices)).

## Writing and research

| Skill | What we used it for | Verdict / catch |
|---|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) · MIT · 77.7K★ | Removing AI tells from captions and scripts | Works well. It won't sound like you unless you give it a sample of your own writing. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) · MIT · 81.4K★ | Finding what people said about a topic in the last 30 days | Great for picking topics. Upvotes aren't facts, so open the sources before you quote them. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · Apache-2.0 · 125K★ | Shorter, cheaper Claude answers (`/caveman`, "stop caveman") | Saves tokens. Skip it when you're learning a new codebase and need the explanation. |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) · no license file · 239K★ | Four rules that keep Claude's diffs small | Fewer surprise rewrites. It favours caution over speed, so trivial fixes feel slower. |

## Video, audio and design

| Skill | What we used it for | Verdict / catch |
|---|---|---|
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · MIT · 14.7K★ | Cutting, loudness and exports for every reel | It measures duration, frame size and audio before saying done. It won't pick the interesting cut for you. |
| [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) · MIT · 28.5K★ | Local text-to-speech tests | Runs offline. We kept a cloud voice for the published reels. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · Apache-2.0 · 123K★ | Critiquing and polishing frontend UI | Installed and used; not covered in a reel yet. |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) · MIT · 126K★ | Making landing pages look less generic | Installed and used; not covered in a reel yet. |
| [google-labs-code/design.md](https://github.com/google-labs-code/design.md) · Apache-2.0 · 29.6K★ | A `DESIGN.md` file so every app shares one look | Useful format. Third-party brand analyses built on it are unofficial. |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · license: see repo · 26.3K★ | Short films made in code, in named styles | Installed; GitHub reports no standard license, so check the repo before commercial use. |

## Building and reviewing skills

| Skill | What we used it for | Verdict / catch |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) (skill-creator, frontend-design, webapp-testing) · 205K★ | Writing new skills, testing local web apps | skill-creator runs test prompts with and without the skill, then tunes the description. Doing something once? Just ask Claude. Every week? Make it a skill. |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) · Apache-2.0 · 29K★ | Scanning a skill before installing it | Installed as a first pass before installing skills. Still read the files yourself. |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) · MIT · 7.3K★ | `/security-review` on a branch before shipping | It only reviews the diff against `origin/HEAD`, so it is not a full audit. Its README says it is not hardened against prompt injection. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · Apache-2.0 · 158K★ | A knowledge graph of a codebase to answer architecture questions | Installed and used; not covered in a reel yet. |

## Instagram and marketing

| Skill | What we used it for | Verdict / catch |
|---|---|---|
| [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) · MIT · 12.4K★ | Hook scoring, caption linting, virality research | The scripts are stdlib-only, with no network. The hook score didn't separate our top reels from our bottom ones, so use it only to filter out weak hooks. |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · MIT · 64.8K★ | Copywriting, CRO and content strategy prompts | A broad toolkit. Install only the skills you need, because too many skills dilute triggering. |
| [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) · MIT · 2.2K★ | Predicting a reel's virality before posting | It's in beta. It scored our most-viewed reel's hook 27/100, so treat it as a prediction, not a result. |

## Trading

| Skill | What we used it for | Verdict / catch |
|---|---|---|
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) · MIT · 11.8K★ | 11 skills: scanner, news, entry/exit plans, sizing, risk check, alerts, a broker ticket for Alpaca, and a Congress trade tracker | Installed and kept on **paper trading**. Every order needs your explicit yes, and the risk check blocks trades over your limits. Not covered in a reel yet. This is not financial advice. |

## Our own tools

- [claude-reel-engine](https://github.com/ZaibiMohammed/claude-reel-engine): reels rendered in code, with automatic QA.
- [instagram-highlight-covers](https://github.com/ZaibiMohammed/instagram-highlight-covers): matching highlight covers and intro stories.
- [claude-code-tested-practices](https://github.com/ZaibiMohammed/claude-code-tested-practices): 31 fact-checked Claude Code practices.

## License

Text: CC BY 4.0. The linked projects keep their own licenses.
