# Video Director

Directs AI video from a still, a script or a voiceover. One action per clip, camera with a reason, continuity across clips, shot lists and cut rhythm for reels.

By Ponce de León Studio. Free.

## Install

**Claude (desktop or claude.ai):** Settings > Capabilities > Skills > Upload skill, and pick `video-director.skill` from the [`dist`](../../dist) folder. Make sure Code execution is on. Then just ask for what you need in a new chat. The skill loads on its own.

**Claude Code:** unzip `dist/video-director.skill` into `~/.claude/skills/` (you get `~/.claude/skills/video-director/SKILL.md`).

**Any other AI tool (ChatGPT, Gemini, Cursor and so on):** open `SKILL.md`, copy everything and paste it as the first message or into the custom instructions, then ask for your prompt.

## How to talk to it

Describe the shot in plain words. You do not need to know the vocabulary, that is the skill's job. Some starting points:

- "Animate this still for Kling, 5 seconds."
- "Turn this voiceover into a shot list for a 30 second reel."
- "My clip looks floaty and the face changes. Fix the prompt."

Attach a reference image whenever you have one. The skill works best when it rebuilds what is actually in your reference instead of inventing.

Follow @poncedeleon.studio for more.
