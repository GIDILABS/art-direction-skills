<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Art Direction Skills by Ponce de León Studio" width="100%">
</picture>

Seven free Claude skills that art-direct your AI images and video. Five looks and two director skills, all built at [Ponce de León Studio](https://poncedeleon.studio).

A prompt describes an image. Direction decides one. These skills make the decisions with you: framing, casting, wardrobe, light, camera, lens, grade. You describe the shot in plain words and get a finished prompt back.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-looks-dark.png">
  <img src="assets/h-looks-light.png" alt="The looks" width="100%">
</picture>

| Skill | The look |
|---|---|
| [Clinical Editorial](skills/clinical-editorial) | Sharp, severe high fashion. SCHÖN and 032C energy, hard strobe, bold graphic color or stark black and white. |
| [TABLEAU](skills/tableau) | Soft painterly studio editorial. A matte oil painting first, a photo second. Hand-painted backdrops, washed pastels, one element in mid-air. |
| [IMAX Cinema](skills/imax-cinema) | Large-format cinema realism. 65mm IMAX film, monumental scale, motivated light, Kodak Vision3. Images and video. |
| [Athletic Film Editorial](skills/athletic-film-editorial) | Unretouched sportswear campaign on film. Locked character, one body, faded grade, grain recipe and reel rhythm. |
| [Experimental Packshot](skills/experimental-packshot) | Luxury product briefs. Five premium gradients with hex codes, camera, lens, light, filters and grade, each with its reason. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-directors-dark.png">
  <img src="assets/h-directors-light.png" alt="Director skills" width="100%">
</picture>

| Skill | What it does |
|---|---|
| [Image Director](skills/image-director) | Reads your reference, makes the calls and writes the prompt in the order models actually listen to. Edit passes, series, product into scene. |
| [Video Director](skills/video-director) | From a still, a script or a voiceover to clips and a cut. One action per clip, camera with a reason, shot lists and reel rhythm. |

Use them together: a look decides the aesthetic, a director gets it out of the model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-install-dark.png">
  <img src="assets/h-install-light.png" alt="Install" width="100%">
</picture>

**Claude (desktop or claude.ai).** Download the `.skill` files you want from [`dist`](dist) (or everything at once in [`ART_DIRECTION_SKILLS_FREE.zip`](dist/ART_DIRECTION_SKILLS_FREE.zip)). Then Settings > Capabilities > Skills > Upload skill. Turn on Code execution. Install as many as you like, Claude picks the right one from what you ask.

**Claude Code.** Add this repo as a plugin marketplace and install everything at once:

```
/plugin marketplace add poncedeleon-studio/art-direction-skills
/plugin install art-direction-skills@art-direction-skills
```

Or copy single folders from [`skills`](skills) into `~/.claude/skills/`.

**Any other AI tool.** Open a skill's `SKILL.md`, copy it, and paste it as the first message or into custom instructions.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-rules-dark.png">
  <img src="assets/h-rules-light.png" alt="How to direct" width="100%">
</picture>

1. **Attach a reference.** The skills rebuild what is actually in your image instead of inventing.
2. **One series, one camera body.** Change the lens, never the body, inside a set.
3. **Say what the subject is doing.** A verb and an energy, never "confident" or "elegant".

<a href="https://instagram.com/poncedeleon.studio">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.png">
  <img src="assets/footer-light.png" alt="Made at Ponce de León Studio. Follow @poncedeleon.studio for new looks." width="100%">
</picture>
</a>

Free for personal and commercial work. See [LICENSE.md](LICENSE.md).
