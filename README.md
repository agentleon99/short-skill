# short-skill

A Claude skill for writing timed 15–60s vertical video scripts (TikTok, Reels, Shorts), with a story mode for comedy shorts and micro dramas and an explainer mode for animated educational shorts.

## Install

**Claude Code** (any computer):

```bash
git clone https://github.com/agentleon99/short-skill.git
mkdir -p ~/.claude/skills
cp -r short-skill/short ~/.claude/skills/short
```

Restart Claude Code, then type `/short` followed by your idea.

**Claude app:** zip the `short` folder and upload it under Settings → Capabilities → Skills.

## Update

Edit `short/SKILL.md`, commit and push. On other computers run `git pull` and copy the folder again.

## Credit

Adapted from `short-form-script` in [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) (MIT).
