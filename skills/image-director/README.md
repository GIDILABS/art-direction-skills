# Image Director

Directs any image model end to end. Reads your reference, makes the calls, writes the prompt in the right order, and plans the edit passes, series and product-into-scene work.

By Ponce de León Studio. Free.

## Install

**Claude (desktop or claude.ai):** Settings > Capabilities > Skills > Upload skill, and pick `image-director.skill` from the [`dist`](../../dist) folder. Make sure Code execution is on. Then just ask for what you need in a new chat. The skill loads on its own.

**Claude Code:** unzip `dist/image-director.skill` into `~/.claude/skills/` (you get `~/.claude/skills/image-director/SKILL.md`).

**Any other AI tool (ChatGPT, Gemini, Cursor and so on):** open `SKILL.md`, copy everything and paste it as the first message or into the custom instructions, then ask for your prompt.

## How to talk to it

Describe the shot in plain words. You do not need to know the vocabulary, that is the skill's job. Some starting points:

- "Here is my reference. Rebuild it as a Nano Banana prompt."
- "This prompt keeps coming out generic. Fix it."
- "Put my product from @image2 into the scene from @image1."

Attach a reference image whenever you have one. The skill works best when it rebuilds what is actually in your reference instead of inventing.

Follow @poncedeleon.studio for more.
