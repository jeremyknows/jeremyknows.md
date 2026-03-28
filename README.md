# jeremyknows

An agent skill for writing in Jeremy Jannielli's public voice — distilled from 9,800 original tweets across 5 years on X.

Inspired by [@jackbutcher](https://github.com/visualizevalue/jackbutcher.md)'s open-source writing voice work.

---

## What it does

- Matches Jeremy's four writing modes: **community operator**, **builder/shipping**, **launch/promo**, **personal sincerity**
- Provides structural, tonal, and vocabulary guidance drawn from the real archive
- Includes a 4-point voice validation gate before output
- Ships with anti-patterns, exemplars, live winners, and a full voice profile
- Accounts for voice evolution across phases (2021 ecosystem decoder → 2026 technologist/builder)

## What it doesn't do

This is a **voice training tool** — it shapes content when intent is already clear. It won't generate novel positions from scratch or decide what to say. Bring the idea; the skill shapes how it sounds.

---

## Install

### Claude Code / OpenClaw

```bash
git clone https://github.com/jeremyknows/jeremyknows.md ~/.openclaw/skills/jeremyknows
```

### Cursor / Claude Desktop (custom skills folder)

```bash
git clone https://github.com/jeremyknows/jeremyknows.md ~/path/to/your/skills/jeremyknows
```

Then reference `jeremyknows/SKILL.md` in your agent config.

---

## Usage

Just describe what you want to write:

> *"Write a thread about shipping a new feature this week"*

> *"Draft a community reply to a frustrated collector"*

> *"Write a personal post about my 3-year work anniversary"*

> *"Quote-tweet this with something that sounds like me"*

The skill picks the right mode, drafts in Jeremy's voice, and runs a 4-point validation gate before delivering output.

**For threads:** add "expand the hook" or "more in [1]" if you want the opening tweet to pull readers in with more substance. Default output is punchy/compressed, matching the archive median.

---

## File structure

```
jeremyknows/
├── SKILL.md                        # Skill instructions + frontmatter
├── README.md                       # This file
├── LICENSE.txt                     # MIT
├── .gitignore
└── references/
    ├── voice-profile.md            # Core voice analysis — modes, registers, structural habits
    ├── anti-patterns.md            # Tonal failures, phrasing blacklist, mode-specific misses
    ├── exemplars.md                # Rewrite pairs and structural examples
    └── live-winners.md             # Recent post-ready anchors + skill behavior notes
```

---

## Adapting for your own voice

This skill was built from a real X archive using a multi-agent analysis pipeline:
- 9,800 original tweets filtered from 51,204 total
- Quantitative analysis (shape, perspective, punctuation, structure)
- Qualitative analysis (rhetorical devices, thematic clusters, negative space, evolution)
- Synthesis into voice-profile.md, anti-patterns.md, exemplars.md, live-winners.md

To build a version for your own voice:
1. Export your X archive
2. Run your corpus through a similar analysis pipeline (or do it manually)
3. Replace the four `references/` files with your own voice profile
4. Update the `name` field in `SKILL.md` frontmatter to match your directory name

The skill structure is generic — only the reference files are Jeremy-specific.

---

## Maintenance

The `references/voice-profile.md` has a staleness warning threshold of 14 days and recommends refresh every 2–4 weeks. If you're actively posting and want the skill to stay current, update `live-winners.md` with posts that cleared the "would I actually post this?" test.

---

## License

MIT — see [LICENSE.txt](LICENSE.txt)
