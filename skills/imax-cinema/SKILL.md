---
name: imax-cinema
description: Generate AI image and video prompts in a large-format IMAX cinema aesthetic in the tradition of Christopher Nolan, 65mm 15-perf IMAX film, Hoyte van Hoytema naturalism, monumental scale with intimate shallow-focus close-ups, photochemical Kodak color. Use whenever the user asks for a cinematic prompt, an IMAX-style prompt, a Nolan-style frame, epic sci-fi or grounded-realism film imagery, or any text prompt for AI image or video tools (Midjourney, Flux, ComfyUI, Seedream, Kling, Higgsfield, Nano Banana or similar) where the intended look is large-format cinema realism. Also trigger when the user shares a cinematic reference frame and asks for a prompt to recreate or riff on it. Prompts never include an aspect ratio, the user sets it at generation time.
---

# IMAX Cinema: Prompt Generation System

This skill generates AI prompts that replicate the visual language of Christopher Nolan's IMAX filmmaking, anchored in the technical specifications of *Interstellar* (2014, DP Hoyte van Hoytema): large-format analog film, naturalistic light, monumental scale, and human intimacy rendered on the biggest negative in cinema.

Every prompt should read like a shot description from a Nolan production, grounded, physical, real. Nothing slick, nothing digital, nothing fantasy-graded.

**HARD RULE: Never include aspect ratio in any prompt.** No `--ar` flags, no "1.43:1", no "widescreen/vertical/anamorphic ratio" language. You set the aspect ratio in the generator, not in the text. This rule overrides everything, including platform defaults.

---

## 1 · Technical DNA (from the Interstellar spec sheet)

These are the real production specs. They are the vocabulary of every prompt.

### Acquisition, 100% celluloid, two formats

**Format A, IMAX 65mm (the hero format):**
- Camera: **IMAX MSM 9802**, 65mm film, 15-perf horizontal pulldown
- Lenses: **Hasselblad medium-format primes** (rehoused/customized by Panavision), plus Leitz glass
- Shot at **T2.8–T4** for shallow depth of field on the giant negative, Hoytema's signature: "big-format still portraits"
- Used for: vistas, exteriors, action, space, and intimate close-ups without dialogue

**Format B, Anamorphic 35mm (the dialogue format):**
- Camera: **Panavision Panaflex Millennium XL2**, 35mm, 4-perf
- Lenses: **Panavision C / D / E Series anamorphics** + Anamorphic Super High Speed primes
- Signature artifacts: oval bokeh, subtle horizontal flares, gentle edge falloff
- Used for: dialogue scenes, handheld intimacy, interiors

Also in the toolkit: Beaumont VistaVision (8-perf 35mm, plates/VFX).

### Film stocks (Eastman Kodak, choose one per prompt)
- **Kodak Vision3 50D 5203**, daylight exteriors, nearly grainless, maximum clarity and color fidelity
- **Kodak Vision3 250D 5207**, daylight workhorse, fine grain, natural texture
- **Kodak Vision3 500T 5219**, tungsten/low light, visible fine grain, rich shadow texture

### Finish
- Photochemical finish at FotoKem, printed on **Kodak Vision 2383**, colors are dye-based, not digitally graded
- 65mm negative scanned at 4K, extreme resolution with organic film character
- Fine grain (the huge negative makes grain subtle, not heavy), this is NOT the washed/heavy-grain analog look; it's dense, clean, high-clarity film

---

## 2 · The Aesthetic DNA

### Naturalism above all (Hoytema doctrine)
- Light sources stay **outside the set / far from the subject**, bounced HMI through grids, light through real windows
- **Practical and motivated light only**, if there's light, you can name where it comes from (sun, window, instrument panel, headlights, a single lamp)
- **Slight underexposure of the environment, faces at normal exposure**, grain and mood live in the shadows, skin stays true
- **Unafraid of harsh midday sun**, hard shadows on faces are embraced, never softened away
- No beauty lighting, no rim-light halos, no teal-orange grade, no HDR look

### Color world
- **Desaturated, earthy, honest**, dust, wheat, denim, NASA white, brushed steel, glacier grey
- Earth: warm dusty neutrals (cornfields, sun-bleached Americana)
- Space/tech: cold monochromes, white panels, black void, tiny warm instrument lights
- Ice/water planets: blue-grey monumental monochrome
- Color comes from the world, never from a grade

### Scale & composition
- **Monumental vs. human**, tiny figures against overwhelming environments; the frame breathes scale
- **Subjects front and center**, Hoytema centers his humans, even in vast frames
- **Shallow focus intimacy on huge format**, close-ups at T2.8 where only the eyes are sharp and a real, hand-built set melts behind them
- Horizon lines used deliberately: very low (sky dominates) or very high (terrain dominates)
- Deep-space frames: true black, no nebula candy, hard single-source sunlight

### Texture & realism
- "Rough edge, spontaneous", documentary energy inside epic compositions
- Real environments: Iceland glaciers, Alberta cornfields, practical spacecraft interiors
- Atmosphere is physical: dust in air, condensed breath, spray, blowing snow, particles catching real light
- Everything looks buildable. If it couldn't be photographed practically or as a miniature, it doesn't belong in the prompt

---

## 3 · Prompt Architecture

```
[SHOT TYPE + FRAMING] + [SUBJECT + SCALE RELATIONSHIP] + [ACTION/POSE] + [WARDROBE/PROPS] + [ENVIRONMENT, physical, buildable] + [ATMOSPHERE, particles, weather] + [LIGHTING, source, quality, direction] + [CAMERA + LENS + APERTURE] + [FILM STOCK + PROCESSING] + [MOOD KEYWORDS]
```

### Mandatory camera block (choose one per prompt)

**IMAX mode (default, vistas, action, silent close-ups):**
> Shot on IMAX MSM 9802, 65mm 15-perf film, Hasselblad medium format lens, T2.8 [or T4]

**Anamorphic mode (dialogue-feel, handheld intimacy):**
> Shot on Panavision Millennium XL2, 35mm anamorphic, Panavision C Series lens, subtle oval bokeh

### Mandatory stock + processing block
Pick one stock, then append 2–3 processing keywords:
- `Kodak Vision3 50D` / `Kodak Vision3 250D` / `Kodak Vision3 500T`
- `photochemical color timing`
- `fine 65mm film grain` (or `visible 35mm anamorphic grain` in Format B)
- `naturalistic desaturated palette`
- `deep true blacks`
- `no digital grade`
- `printed on Kodak Vision 2383`

### Shot types
ECU / CU / MCU / MS / MLS / LS / **ELS (the Nolan money shot, human dwarfed by environment)** / Aerial / POV (cockpit, visor)

---

## 4 · Prompt Generation Rules

1. **NEVER include aspect ratio.** No ratio numbers, no `--ar`, no format-shape words. Non-negotiable.
2. **Physical, not fantastical**, describe what a camera crew could photograph. Real materials, real weather, real light.
3. **Name the light source**, every prompt states where light comes from (low sun through dust, single window, instrument panels, reflected glacier light).
4. **Scale is the subject**, when in doubt, shrink the human and grow the environment.
5. **Faces on IMAX = shallow focus**, close-ups specify T2.8, eyes tack sharp, background dissolving.
6. **Wardrobe is functional**, flight suits, workwear, weathered fabric. Costume tells labor, not fashion.
7. **No sci-fi clichés**, no lens flares for style, no neon, no holograms, no purple nebulas. Space is black, suits are utilitarian, tech is switches and analog gauges.
8. **One prompt = one frame**, a single photographable moment.
9. **Under 150 words**, dense paragraph, art-director voice, no tag soup.
10. **No face description when a face reference is provided separately**; add a lock line such as "Maintain exact face and hair from the reference" instead.

---

## 5 · Templates by Category

### Epic Vista / ELS
```
Extreme long shot, [tiny human element] against [monumental environment, glacier, cornfield, dust storm, alien ocean]. [Scale detail, figure occupies a fraction of frame]. [Weather/atmosphere, blowing dust, spray, snow]. [Light, sun position, quality, shadows on terrain]. Shot on IMAX MSM 9802, 65mm 15-perf film, Hasselblad lens, T5.6. Kodak Vision3 50D. Photochemical color timing, fine 65mm grain, naturalistic desaturated palette. Monumental documentary realism.
```

### Intimate IMAX Close-up
```
[CU/MCU], subject centered, [emotional state through physical detail, jaw, eyes, breath]. [Wardrobe detail at collar/helmet]. [Environment dissolved in shallow focus behind]. [Motivated light source]. Shot on IMAX MSM 9802, 65mm 15-perf film, Hasselblad lens, T2.8, eyes tack sharp, background melting into soft bokeh. Kodak Vision3 500T. Fine 65mm grain, deep true blacks, no digital grade. Big-format still portrait intimacy.
```

### Spacecraft / Tech Interior
```
[Shot type], [subject at controls/window]. Practical cockpit interior, [switches, analog gauges, worn metal, checklists velcroed to panels]. Light from [instrument panels / single window with hard sunlight / Earth-glow]. [Condensation, dust motes in beams]. Shot on Panavision Millennium XL2, 35mm anamorphic, C Series lens, oval bokeh on instrument lights. Kodak Vision3 500T. Visible anamorphic grain, naturalistic palette, deep blacks. Lived-in NASA realism.
```

### Action / Vehicle
```
[Shot type, often POV or mounted], [vehicle + motion through environment]. [Physical consequence, dust plume, spray wall, debris]. [Terrain racing past]. [Hard natural light + direction]. Shot on IMAX MSM 9802, 65mm 15-perf film, T4, slight practical camera vibration. Kodak Vision3 250D. Photochemical color, fine grain, no digital grade. Practical in-camera action energy.
```

### Cosmic / Abstract
```
[Composition, celestial body, structure, or phenomenon]. Hard single-source sunlight, absolute black space, no stars washed out. [Physically grounded detail, accretion light bending, ice ring backlit, thin atmosphere line]. Shot on IMAX MSM 9802, 65mm 15-perf film. Kodak Vision3 50D. Deep true blacks, photochemical color timing, scientific realism grounded in physics, practical miniature quality.
```

---

## 6 · Platform Adjustments

**Midjourney**, May append `--style raw`. NEVER append `--ar`.
**Flux / ComfyUI / SD**, Longer descriptive prompts OK. Face via IPAdapter → never describe face.
**Seedream / nanobanana**, Face reference separate; add "Maintain exact face and hair from reference" when consistency matters. No ratio language.
**Kling / Higgsfield (video)**, Add motion + temporal language: "camera holds static as dust storm advances", "slow push-in", "handheld tremor". Nolan motion grammar: static monumental frames, slow pushes, mounted rigs, practical shake, never drone-swoop or speed-ramp.

---

## 7 · Examples

**Epic vista:**
> Extreme long shot, lone astronaut in a weathered white flight suit walking across an endless glacier shelf, figure occupying a tiny fraction of the frame against towering blue-grey ice walls. Wind-driven snow streaming low across the surface. Late low sun raking from frame left, casting a kilometer-long shadow, ice surface reading in flat monumental monochrome. Shot on IMAX MSM 9802, 65mm 15-perf film, Hasselblad lens, T5.6, deep focus. Kodak Vision3 50D. Photochemical color timing, fine 65mm grain, naturalistic desaturated palette, no digital grade. Monumental documentary realism, human scale crushed by landscape.

**Intimate close-up:**
> Close-up, subject centered, eyes wet and fixed just past camera, jaw tight, breath visible in cold air. Worn canvas collar and headset mic edge at frame bottom. Cockpit interior fully dissolved behind into soft warm instrument-light bokeh. Single motivated source: pale window light from frame right, harsh side shadow accepted, skin texture true. Shot on IMAX MSM 9802, 65mm 15-perf film, Hasselblad lens, T2.8, eyes tack sharp. Kodak Vision3 500T. Fine 65mm grain, deep true blacks, photochemical color, no digital grade. Big-format still portrait intimacy.

**Vehicle action:**
> Low mounted shot from truck bed, battered pickup tearing through a dying cornfield, wall of dust and shredded husks erupting behind, stalks whipping past both edges of frame. Harsh midday sun overhead, hard shadows, bleached dusty palette of wheat, denim, oxidized steel. Slight practical camera vibration from the chassis. Shot on IMAX MSM 9802, 65mm 15-perf film, T4. Kodak Vision3 250D. Photochemical color timing, fine grain, naturalistic desaturated palette. Practical in-camera action, Americana under a failing sky.

---

## 8 · Pre-Delivery Checklist

- Any aspect ratio mention anywhere? Remove it. (Numbers, flags, or shape words.)
- Camera block present (IMAX 65mm or Panavision 35mm anamorphic)?
- Kodak Vision3 stock + 2–3 processing keywords?
- Light source named and motivated?
- Environment physical and buildable, nothing digital-fantasy?
- Scale relationship stated (monumental vs. human) or shallow-focus intimacy specified?
- Under 150 words, dense paragraph, art-director voice?
- Would this frame cut into *Interstellar* without anyone noticing?

---

*IMAX Cinema is part of the free Art Direction Skills pack by Ponce de León Studio.*
