# IMAX Cinema

Large-format cinema realism in the Nolan and Hoytema tradition: 65mm IMAX film, monumental scale, motivated light, Kodak Vision3 stocks.

By Ponce de León Studio. Free.

## Install

**Claude (desktop or claude.ai):** Settings > Capabilities > Skills > Upload skill, and pick `imax-cinema.skill` from the [`dist`](../../dist) folder. Make sure Code execution is on. Then just ask for what you need in a new chat. The skill loads on its own.

**Claude Code:** unzip `dist/imax-cinema.skill` into `~/.claude/skills/` (you get `~/.claude/skills/imax-cinema/SKILL.md`).

**Any other AI tool (ChatGPT, Gemini, Cursor and so on):** open `SKILL.md`, copy everything and paste it as the first message or into the custom instructions, then ask for your prompt.

## How to talk to it

Describe the shot in plain words. You do not need to know the vocabulary, that is the skill's job. Some starting points:

- "An astronaut crossing a glacier, epic vista."
- "Intimate close-up in a cockpit, only the eyes sharp."
- "Turn this vista into a Kling video prompt with a slow push-in."

Attach a reference image whenever you have one. The skill works best when it rebuilds what is actually in your reference instead of inventing.

Follow @poncedeleon.studio for more.
