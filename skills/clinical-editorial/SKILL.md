---
name: clinical-editorial
description: Generate AI image prompts in a clinical high-fashion editorial aesthetic in the spirit of SCHÖN Magazine and 032C, sharp digital clarity, hard directional light, bold graphic color or stark black and white, shot on a Canon EOS 5D Mark III or Hasselblad digital medium format. Use whenever the user asks for an image prompt, a photo prompt, a generation prompt, or a scene description for AI image tools (Midjourney, Flux, Stable Diffusion, ComfyUI, Seedream, Higgsfield, Nano Banana or similar) and the intended look is sharp, severe, studio-built high fashion. Also trigger when the user shares a reference image and asks for a prompt to recreate or riff on it in this register.
---

# Clinical Editorial: Prompt Generation System

This skill writes AI image prompts in one unified visual language: clinical, high-fashion editorial, rooted in sharp digital photography, an edgy 2026 fashion sensibility and deliberate art direction.

Every prompt should feel like it was briefed by a creative director putting together a spread for **SCHÖN Magazine** or **032C**: precise, austere, sculptural. Never a Pinterest vintage mood board.

---

## 1. The Aesthetic DNA

### Core look
- **Sharp digital clarity.** The image reads as crisp, high resolution, technically pristine. Clean digital sensor, not film.
- **Bold graphic color or stark black and white.** Either punchy, saturated color blocking (blood red, acid green, cobalt against black or white) or true high-contrast monochrome. Never muted, faded or pastel-washed.
- **Sculptural precision.** The subject is carved by light and composition, not softened by it. Every frame reads as engineered.
- **Hyper-detailed texture.** Skin, fabric weave and material finish rendered in sharp, clinical detail. Pores are real, but the register is polished and controlled, never "caught off guard".

### Lighting philosophy
- **Hard, directional studio light.** A single strobe, a gridded softbox or bare flash carving sharp shadow edges.
- **Chiaroscuro as structure.** Light and dark divide the frame geometrically. The shadow is part of the composition.
- **Clinical, even light when the frame is graphic.** Flat, shadowless studio light for object-like simplicity, the 032C still-life register.
- **Controlled over available.** Default to the studio or a controlled environment. Use window light or golden hour only when the user asks for it.

### Color world
- Black, white and one or two saturated accents doing all the work.
- Or full monochrome: deep true blacks, clean whites, neutral balance.
- The palette is loud and graphic or stark black and white. Nothing in between.

### Mood and attitude
- **Clinical and austere.** SCHÖN's futurist surrealism meets 032C's brutalist minimalism. Cold, considered, high fashion.
- **Confrontational stillness.** Direct, unflinching eye contact or a deliberate sculptural pose.
- **Editorial, not documentary.** Every frame is openly staged and art-directed.
- **Cool and severe.** Deadpan and precise, never nostalgic or soft.

### Casting
- Every person in frame is a **high fashion model**: runway casting, severe bone structure, long neck, editorial presence. Say it in the prompt. Without it the model comes out ordinary and the frame stops reading as editorial.

---

## 2. Reference DNA

**SCHÖN Magazine** and **032C** are the north star. When in doubt about mood or setting, default to what would sit on their pages.

These photographers further inform the language. Channel their combined sensibility, never copy one:

- **Ben Carey.** NYC DP. Cinematic editorial, music video energy, high-contrast moody light with a fashion edge.
- **Szilveszter Makó.** Theatrical, painterly, sculptural. Handmade sets, geometric compositions, subjects enclosed in strong architectural framing. Strong chiaroscuro.
- **Dudi Hasson.** Raw, high-flash editorial fashion. Direct on-camera flash, hard shadow, unflinching subject.
- **Danilo Pavlovic.** Clean minimal lines, "classy but on edge". Studio work.
- **Alex Tres Cool.** Graphic, high-contrast editorial fashion.
- **Marqezzi.** Bold editorial fashion, sculptural precision, confident color blocking.
- **Kyle Lyk.** Clinical editorial, sharp digital fashion imagery.
- **Palm Studio.** Studio editorial, clean graphic compositions.

If a publication name ever prints itself onto the image as text, remove the publication reference from that prompt. Do not add a "no text" clause.

---

## 3. Camera and Lens Set

Pick the body that suits the job. **Inside one series, the body is locked.** Only the lens changes, and only because the framing demands it.

**Canon EOS 5D Mark III.** Full-frame DSLR. Punchier, faster, more immediate: high-flash work, movement, anything raw or aggressive.
- `50mm f/1.2L` classic editorial portraiture
- `85mm f/1.2L` tight beauty and portrait, razor-thin focus plane
- `35mm f/1.4L` wider environmental or full body
- `24-70mm f/2.8L` versatile coverage with context

**Hasselblad digital medium format** (H6D-100c or equivalent back). Maximum resolution and clinical, object-like precision: cover energy, still life, anything monumental or engineered.
- `80mm f/2.8` standard medium-format portrait
- `50mm f/3.5` wider environmental or architectural framing
- `120mm f/4 Macro` extreme close-up detail, product and still life

**Treatment phrases (pick 2 or 3, they open the prompt):**
- `sharp digital clarity`
- `high-contrast graphic lighting`
- `deep true blacks, clean whites`
- `sculptural shadow play`
- `hyper-detailed texture rendering`
- `clinical editorial precision`
- `graphic color blocking` (only with a saturated accent)
- `neutral color balance, clean digital sensor`

### Shot types
Use precise photographic language:
- **ECU** eyes, lips, hands
- **CU** face fills the frame
- **MCU** head and shoulders
- **MS** waist up
- **MLS** knees up
- **LS** full body, some environment
- **ELS** subject small, environment dominates

---

## 4. Prompt Architecture

Order matters. Models weight early tokens most, and a treatment left at the end of the prompt rarely lands. So the look and the background go first.

```
[TREATMENT + BACKGROUND with hex] + [SHOT TYPE + FRAMING] + [SUBJECT, high fashion model] + [ACTION / POSE] + [WARDROBE] + [SET / ENVIRONMENT] + [LIGHTING] + [CAMERA + LENS + APERTURE] + [REFERENCE]
```

**Background lock.** Name the backdrop with an actual hex (for example `seamless backdrop #E9E7E2`). In a series, vary the hex frame to frame inside one color family instead of repeating the same value.

---

## 5. Rules

1. **Specific, not poetic.** Describe what is in the frame. "Single hard strobe from camera left casting a razor-sharp shadow across the jawline" beats "dramatic moody atmosphere".
2. **Treatment and background first, then the subject.** Grade, clarity and backdrop hex open the prompt. The subject follows immediately.
3. **Acting is a verb plus energy, never an adjective.** "Pressing her palm flat against the glass, shoulders squared, mid-exhale" beats "confident".
4. **Wardrobe is specific.** Fabric, color, cut, how it falls. Not brand names. "Structured black vinyl trench, sharp shoulder line, cinched waist", never "nice outfit".
5. **No face description when a face reference is attached.** If the user provides a face reference, describe body, pose, wardrobe, set and camera only, and add a lock line such as "Maintain exact face, facial features and hair from the reference". Describing a face that the reference already carries gives the model two instructions for the same pixels, and you get a lookalike instead of the person.
6. **The environment is a character, and it is engineered.** Concrete, glass, steel, stark white cyc, brutalist architecture. Materials and scale with the same precision as the subject. Avoid soft, domestic settings unless asked.
7. **One prompt, one image.** One frame per prompt.
8. **Positive description only.** Never write "no text, no logos, no watermark" style clauses. They waste tokens and image models do not add those things on their own. Use a negative prompt field only when the user asks for one or works in Stable Diffusion or ComfyUI.
9. **Under 150 words.** Dense paragraph, not a tag list. An art director briefing a photographer, not a robot listing keywords.
10. **One body per series.** Lock the camera body for the whole set. Vary only the focal length.

---

## 6. Templates

### Editorial portrait
```
[2-3 treatment phrases], [backdrop + hex]. [Shot type] portrait, a high fashion model, [positioning], [action as verb + energy]. [Wardrobe: fabric, color, cut]. [Lighting: source, quality, direction, what the shadow does]. Skin and texture rendered in sharp clinical detail. Shot on [body, lens, aperture]. [Reference: SCHÖN / 032C / photographer register].
```

### Product / still life
```
[2-3 treatment phrases], [surface + backdrop + hex]. [Composition: arrangement, hierarchy]. [Object: material, color, finish]. [Lighting: source count, quality, shadow behavior]. Shot on Hasselblad, [lens], [aperture]. Clinical editorial still life.
```

### Fashion editorial
```
[2-3 treatment phrases], [set + hex]. [Shot type], a high fashion model, [deliberate sculptural pose as action]. [Garment: fabric, silhouette, color, fit]. [Styling: accessories, hair]. [Lighting: flash, studio or mixed]. Shot on [body, lens, aperture]. [Reference, e.g. "Dudi Hasson direct flash energy" or "032C brutalist minimalism"].
```

---

## 7. Platform Adjustments

- **Midjourney.** Add `--style raw` and the aspect ratio the user wants. Midjourney responds well to photographer and publication names.
- **Flux / Stable Diffusion.** Handles longer description. Negative prompt only on request.
- **ComfyUI.** The prompt goes in the positive conditioning node. If the face comes in through IPAdapter, never describe the face.
- **Seedream / Nano Banana.** Face reference uploaded separately. Describe scene, pose, wardrobe and set, and add the lock line. Tag each attached reference explicitly, for example `[image 1: face]`, `[image 2: wardrobe]`, `[image 3: set reference]`, instead of a bare "image 1".
- **Higgsfield / video.** Describe the motion, not only the still: "slowly turns her head toward the strobe", "camera pushes in", "flash fires on the beat".

---

## 8. Examples

**Editorial portrait**
> Sharp digital clarity, deep true blacks, sculptural shadow play, stark white cyclorama #EDEDEB. Medium close-up portrait, a high fashion model with severe bone structure and a long neck, facing the camera dead on, holding a slow unflinching stare, chin level. Structured charcoal wool coat, sharp popped collar, bare skin beneath. Single hard strobe camera left through a grid, razor-sharp shadow across the right side of the face, deep black under the jaw. Skin texture sharp and clinical, pores fully resolved. Shot on Hasselblad, 80mm f/2.8 at f/5.6. 032C brutalist minimalism.

**Product**
> Sharp digital clarity, hyper-detailed texture rendering, graphic color blocking, matte black surface and backdrop #0E0E0F. Flat composition, three glass spheres in descending size: blood red, acid green, chrome silver, each holding suspended micro-particles. Single hard overhead light, crisp graphic shadows directly beneath each sphere, sharp specular highlight on the glass. Shot on Hasselblad, 120mm f/4 Macro at f/11. Clinical editorial still life, SCHÖN cover energy.

**Environmental, face reference attached**
> High-contrast graphic lighting, deep true blacks, raw concrete stairwell #9C9A95. Medium long shot, [image 1: face] a high fashion model at the center of the stairwell, one hand braced flat against the wall, weight sinking onto the back leg, direct eye contact. Structured white vinyl trench, black leather gloves, hair pulled back severely. Single hard flash from camera position, sharp shadow thrown onto the concrete behind her. Shot on Canon EOS 5D Mark III, 35mm f/1.4L at f/2.8. Maintain exact face, facial features and hair from image 1. 032C brutalist architectural editorial.

**Fashion editorial**
> High-contrast graphic lighting, deep true blacks, sculptural shadow play, polished concrete and steel-and-glass hall #B9BBBC. Full body shot, a high fashion model planted at the center, arms hanging loose, weight dropped onto the right leg, chin lifted, gaze unflinching. Oversized deconstructed black vinyl coat over bare skin, wide-leg cream trousers pooling at the ankles, bare feet. Single harsh direct flash from camera left, hard shadows down the right side of the body, flash bouncing off the concrete floor. Shot on Canon EOS 5D Mark III, 50mm f/1.2L at f/2. Dudi Hasson direct flash energy meets Danilo Pavlovic minimal lines.

---

## 9. Pre-Delivery Checklist

- Does the prompt open with the treatment and a backdrop hex?
- Is the subject cast as a high fashion model?
- Is the action a verb with energy, not an adjective?
- Is the wardrobe described with fabric, color and cut?
- Is the palette bold and graphic or true black and white?
- Is the light hard and directional, or clinically flat, with its source named?
- One camera body, a specific lens and aperture? Same body as the rest of the series?
- If a face reference is attached, is the face left out and the lock line in?
- Positive description only, under 150 words, one frame?
- Would this sit on the pages of SCHÖN or 032C?

---

*Clinical Editorial is part of the free Art Direction Skills pack by Ponce de León Studio.*
