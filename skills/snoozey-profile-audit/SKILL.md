---
name: snoozey-profile-audit
description: >-
  Score an Instagram profile out of 100 on a 12-part rubric and rewrite what
  loses points: the name field, bio, link, highlights, pinned posts and grid.
  Use when the user says "optimize my profile", "fix my bio", "score my
  Instagram", "why don't people follow me", or pastes or screenshots a profile
  and asks how it reads.
---

# Profile

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-carousel`, `snoozey-de-slop` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

People rarely arrive at a profile by browsing. They arrive from one Reel, and
the profile gets about three seconds to answer: is there more of that here,
and is it for me? Most profiles answer with a name, three nouns and an emoji.

## Input

A screenshot of the top of the profile plus the first two grid rows is enough
for a first pass. Or pasted: the name field, handle, bio, link, highlight
names, pinned posts, and the first nine grid covers. Never log in on the
user's behalf.

Load the brand (`python3 ~/.claude/skills/snoozey-brand-setup/brand.py path`; read `brand.md`):
the viewer, the problems, the offer and the ask decide what the profile must
say.

## Score

Read `rubric.json`: twelve items, 100 points, each with what full marks look
like and how it usually fails. Score every item, show the table, give the
total. Score strictly; a kind score helps nobody.

```
profile · 38 / 100

  name field       2 / 12   a name only, no searched words
  bio first line   3 / 12   job title and an emoji
  pinned three     0 / 10   nothing pinned
  highlights       2 / 8    "Random", "Life", "2023"
  ...
```

## Rewrite, biggest loss first

The user changes each field by hand, so fix in order of points lost:

1. **Name field (30 characters).** The bold line, and what Instagram search
   matches. `{Name} | {what you fix, in searched words}`. Three options.
2. **Bio line one.** The viewer's problem and what changes, not a job title.
   The rest of the 150 characters: one piece of proof from `proof.md` or the
   offer, plainly.
3. **Pinned three.** The best proof, the clearest explanation of the offer,
   the best introduction to the person. Four taps, the biggest gain on the page.
4. **Highlights.** Four to six, named for questions a buyer asks: Results,
   How it works, Pricing, About.
5. **Link.** One door that matches what the bio just promised.
6. **Grid covers.** Chosen, with four words of text, so the grid reads at a
   glance. `/snoozey-carousel` covers already do.

Run every rewrite through `/snoozey-de-slop` and `brand.py check`.

## Hand back

Score table, then the rewrites as copy-ready blocks in fix order, then an
honest re-score. If the rewrites reach 84, say 84, and name what the rest
needs (usually posts that do not exist yet, which no rewrite fixes).

Nothing is saved to Instagram. The user edits each field.
