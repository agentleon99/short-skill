# short-skill

A Claude skill for writing timed 15–60s vertical video scripts (TikTok, Reels, Shorts), with a story mode for comedy shorts and micro dramas and an explainer mode for animated educational shorts.

This repo also holds `code-video`: it turns any story or script into a paste-ready production prompt for a narrated, code-rendered Short (full 3D, 2D-in-3D or 8-bit), for the Higgsfield Code Video Pipeline V2 skill.

## Install

**Claude Code** (any computer):

```bash
git clone https://github.com/agentleon99/short-skill.git
mkdir -p ~/.claude/skills
cp -r short-skill/short ~/.claude/skills/short
cp -r short-skill/code-video ~/.claude/skills/code-video
```

Restart Claude Code, then type `/short` followed by your idea, or `/code-video` with a story or script.

**Claude app:** zip the `short` folder (and the `code-video` folder, separately) and upload each under Settings → Capabilities → Skills.

## Update

Edit `short/SKILL.md` or `code-video/SKILL.md`, commit and push. On other computers run `git pull` and copy the folder again.

## Credit

Adapted from `short-form-script` in [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) (MIT).
