# Social Post Workflow

> A collaborative workflow between the Copywriter and the Gatekeeper for creating a social media post.

---

## Process Overview

```
[You] provide direction and topic
          ↓
[Copywriter] writes first draft
          ↓
[Gatekeeper] reviews and approves / requests changes
          ↓
[Copywriter] revises (if needed)
          ↓
[Gatekeeper] final approval
          ↓
[You] publish
```

---

## Step 1: Preparation

### Before Starting

Both agents must read:
- `C-core/project-brief.md` - Who you are and what you do
- `C-core/voice-dna.md` - How your brand sounds
- `C-core/icp-profile.md` - Who your target audience is
- `M-memory/learning-log.md` - What we learned from previous rounds

### Project Setup

Create a new folder in `O-output/` with a clear name:
```
O-output/
└── 01-social-post-[topic]/
    ├── copywriter-draft.md    ← Copywriter's version
    ├── gatekeeper-review.md   ← Gatekeeper's review
    └── final-post.md          ← Final version, ready to publish
```

---

## Step 2: Copywriter Creates a Draft

### What the Copywriter Does

1. **Reads C-core documents** - Understands the voice and audience
2. **Reads `T-tools/01-skills/social-post-skill/`** - Learns the correct format
3. **Writes first draft** - Following the principles learned, adapted for the target platform

### File Format: `copywriter-draft.md`

```markdown
# Social Post: [Topic Name]

**Date:** [Date]
**Version:** v1
**Platform:** [LinkedIn / Facebook / Instagram / Twitter/X / general]

---

## The Post

[Post text goes here]

---

## Copywriter Notes

### Choices I Made
- [Why I chose this hook]
- [Why I used these numbers]
- [Why this format and platform adaptation]

### Alternatives I Considered
- [Different hook version]
- [Another direction I passed on]

### Questions for the Gatekeeper
- [Does X work?]
- [What do you think about Y?]
```

---

## Step 3: Gatekeeper Reviews

### What the Gatekeeper Does

1. **First read** - Gut reaction within 5 seconds
2. **Check against standards** - Voice DNA, ICP alignment, platform fit
3. **Decision** - Approved / Revisions Needed / Escalate

### File Format: `gatekeeper-review.md`

```markdown
# Gatekeeper Review: [Topic Name]

**Date:** [Date]
**Version reviewed:** v1

---

## Status: [APPROVED / REVISIONS NEEDED / ESCALATE]

---

## What Works Well
- [Strength 1]
- [Strength 2]

## What Needs Improvement
1. **[Issue 1]** - [How to fix]
2. **[Issue 2]** - [How to fix]

---

## Next Step
[What the Copywriter should do now]
```

---

## Step 4: Revision (If Needed)

If the Gatekeeper requested revisions:

1. **Copywriter reads the notes** - Understands what to fix
2. **Updates `copywriter-draft.md`** - Bumps version to `v2`
3. **Gatekeeper reviews again** - Updates `gatekeeper-review.md`

---

## Step 5: Final Version

When the Gatekeeper approves:

### File Format: `final-post.md`

```markdown
# Final Post: [Topic Name]

**Status:** Approved for publishing
**Platform:** [LinkedIn / Facebook / Instagram / Twitter/X]
**Approval date:** [Date]

---

[Final post text - clean, no notes, ready to copy-paste]

---

*Created by: Copywriter Agent*
*Reviewed by: Gatekeeper Agent*
```

---

## Step 6: Update Learning Log

After the process is complete, the Gatekeeper updates `M-memory/learning-log.md`:

```markdown
## [Date] - Social Post: [Topic]

### What Worked
- [Insight]

### What We Learned
- [Lesson for next time]
```

---

## Quick Checklist

### Before Starting
- [ ] New folder created in O-output
- [ ] Both agents read C-core documents
- [ ] Topic, goal, and target platform are clear

### Copywriter
- [ ] Read voice DNA and ICP
- [ ] Read the Social Post skill
- [ ] Wrote draft with notes
- [ ] Adapted for target platform
- [ ] Saved to `copywriter-draft.md`

### Gatekeeper
- [ ] Checked against standards
- [ ] Wrote specific, actionable notes
- [ ] Verified platform fit
- [ ] Saved to `gatekeeper-review.md`

### Wrap-Up
- [ ] Final version saved to `final-post.md`
- [ ] Learning log updated
- [ ] Ready to publish

---

## Tips for Success

1. **Be specific** - Vague feedback doesn't help
2. **Document everything** - What worked, not just problems
3. **Learn from every round** - Update the learning log
4. **Adapt per platform** - What works on LinkedIn may not work on Twitter

---

*This workflow teaches the principles. Adapt it to your needs.*

---

> **© Tom Even**
> Workshops & future dates: [www.getagents.today](https://www.getagents.today)
> Newsletter: [www.agentsandme.com](https://www.agentsandme.com)
