# snoozey-profile-audit

**Score your Instagram profile out of 100 on a 12-part rubric, then fix the biggest losses first.**

A skill for [Claude Code](https://claude.com/claude-code), by [snoozey](https://snoozeyai.com).

## Who it is for

Anyone whose Reels get views and whose profile gets no follows.

## What it does

- Scores name field, bio, link, highlights, pinned posts and grid, strictly.
- Rewrites the name field (30 characters, in searched words), the first bio line, the pinned three, highlight names and the link.
- Orders the fixes by points lost, so the first change is the biggest.
- Re-scores honestly, and names what no rewrite can fix, such as posts that do not exist yet.

## What you get

- `snoozey-profile-audit`: the skill and `rubric.json`.
- `snoozey-brand-setup`: the setup skill.

`snoozey-brand-setup` is bundled so this skill works on its own. It is the same copy in every snoozey Instagram repo, so installing several is safe.

## Install

```bash
git clone https://github.com/lukedlsantos/snoozey-profile-audit.git
cp -R snoozey-profile-audit/skills/* ~/.claude/skills/
```

Or copy the folders inside `skills/` into `~/.claude/skills/` by hand. Start a new Claude Code session, then say "set up my brand". `snoozey-brand-setup` asks three short batches of questions and writes a brand folder under `~/.claude/snoozey-brands/`. Every snoozey Instagram skill reads that same folder, so you set it up once.

## Requirements

- Nothing to install. Instructions plus a JSON rubric.

## Optional keys

None. No key is needed and nothing here calls a paid service.

## Works well with

This skill names these skills as optional next steps. Each is a separate install, and this one works without them:

- [snoozey-carousel](https://github.com/lukedlsantos/snoozey-carousel)
- [snoozey-de-slop](https://github.com/lukedlsantos/snoozey-de-slop)

## What it will not do

It never posts, schedules, follows, likes or messages anyone. Every skill ends in text or files you use yourself. A number that is not in your brand folder does not get used.

## More snoozey skills

**Websites**: [snoozey-design](https://github.com/lukedlsantos/snoozey-design), [snoozey-website-samples](https://github.com/lukedlsantos/snoozey-website-samples), [snoozey-quiet-minimal](https://github.com/lukedlsantos/snoozey-quiet-minimal), [snoozey-showcase-video](https://github.com/lukedlsantos/snoozey-showcase-video), [snoozey-seo](https://github.com/lukedlsantos/snoozey-seo), [snoozey-docs](https://github.com/lukedlsantos/snoozey-docs)

**Instagram content**: [snoozey-reels](https://github.com/lukedlsantos/snoozey-reels), [snoozey-carousel](https://github.com/lukedlsantos/snoozey-carousel), [snoozey-captions](https://github.com/lukedlsantos/snoozey-captions), [snoozey-stories](https://github.com/lukedlsantos/snoozey-stories), [snoozey-engage](https://github.com/lukedlsantos/snoozey-engage), [snoozey-repurpose](https://github.com/lukedlsantos/snoozey-repurpose), [snoozey-content-plan](https://github.com/lukedlsantos/snoozey-content-plan), [snoozey-scout](https://github.com/lukedlsantos/snoozey-scout), [snoozey-proof](https://github.com/lukedlsantos/snoozey-proof), [snoozey-review](https://github.com/lukedlsantos/snoozey-review), [snoozey-de-slop](https://github.com/lukedlsantos/snoozey-de-slop)

**Sales and video**: [snoozey-gtm](https://github.com/lukedlsantos/snoozey-gtm), [snoozey-capcut-editor](https://github.com/lukedlsantos/snoozey-capcut-editor)

**Also**: [snoozey-reel-copy](https://github.com/lukedlsantos/snoozey-reel-copy), [reanimate-snoozey](https://github.com/lukedlsantos/reanimate-snoozey), [snoozey-humanizer](https://github.com/lukedlsantos/snoozey-humanizer)

## Credits and licence

Built on Jake Schincariol's MIT-licensed `instagram-agent-skill`. See `NOTICE.md`.

MIT. See `LICENSE`.
