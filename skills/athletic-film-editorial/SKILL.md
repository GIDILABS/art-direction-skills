---
name: athletic-film-editorial
description: Art direction system for athletic and sportswear editorial stills, clips and GIFs. Locked character, one camera body on film, a faded editorial grade, one light source, acting instead of adjectives, grain and post recipe, and edit rhythm for reels. Use whenever the user wants prompts for sportswear, running, training or athleisure imagery or video that should look like an unretouched film campaign.
---

# Athletic Film Editorial

A look built from four kinds of reference: studio frames on an oxblood wall with a teal floor (pastel color-blocked sportswear, hard key, warm skin), a concrete-wall stretch frame (tonal grey sportswear, overcast softness, muted grade) and a rotated rooftop frame (cool blue, underexposed film, flat sun). What they share is the system below. Every image, clip and GIF in a series answers to it.

The sample character (M01) and wardrobe below are a worked example. Swap in your own character and outfit, but keep the structure: one locked description, restated word for word in every prompt.

Write prompts in English. Never write negative clauses (no text, no logos, etc). Grade, grain and background hex go FIRST in the prompt, then acting, then styling, then camera.

---

## 1. Character lock (example: M01)

If your generator supports saved characters or elements (for example a Higgsfield element or a character reference image), save your character once and give it a tag, here `@your-character`. Every prompt opens the subject with that tag and then restates the lock block word for word, so the element and the text agree. If your tool has no elements, attach the character reference image and tag it explicitly, for example `[image 1: character]`. Change wardrobe only when the brief asks.

> @your-character, a high fashion male model in his mid twenties, runway casting, warm brown skin, severe bone structure, sharp angular jaw, high cheekbones, strong straight nose, full lips, dark brown eyes, thick dark brows, dense short black curls escaping from under the cap, close-cropped stubble, a small silver hoop in the earlobe and a silver cuff on the upper ear, lean long-limbed dancer build with sinewy quads and calves

**Wardrobe A (default, tonal):** a five-panel running cap with a sand-beige front, off-white top panel, dark olive side panels and a small white woven label; an oversized sage-grey waffle-mesh long-sleeve top with a wide boat neck, dropped shoulders and long sleeves; sage-grey nylon split running shorts; white ribbed crew socks with a grey side panel; light grey running shoes with sculpted wave soles.

**Wardrobe B (accent):** the same outfit, one piece swapped for the series accent color (see 3). Use only on the frame that is allowed to carry the accent.

---

## 2. Camera

**One body for the whole series: Canon EOS-1V on Kodak Portra 400.** Only the lens changes, and only because the framing demands it.

| Lens | Use | What it does to the face/body |
|---|---|---|
| 24mm | handheld environmental, city and beach wides, low angle | stretches limbs, pulls the background in, energy |
| 35mm | full body in a place, the default for movement | honest, a little closer than comfortable, slight nose and forehead stretch |
| 50mm | three-quarter body, poses against the wall | neutral, catalog-correct |
| 85mm | chest-up and portrait | compresses the face, flatter nose, wall goes soft |
| 135mm | detail: hands on shoe, hoop, waffle texture, sweat on calf | isolates, background melts to tone |

Rules:
- Write the body and the lens in every prompt: `Shot on Canon EOS-1V, 35mm lens, Kodak Portra 400`.
- Lens comparison (35 vs 85) keeps the SAME frame size: move the camera, not the zoom. Same pose, same light, same expression.
- Camera height is a decision too: chest height default, knee height for lunges and stretches, never looking down on him.
- Allowed: a 90 degree rotated frame (the rooftop reference) once per series as a graphic beat.

---

## 3. Color

**Grade lock, always first in the prompt:**

> Faded editorial film grade, muted desaturated palette with lifted milky blacks and a cool grey-green cast, warm brown skin held true, fine organic 35mm grain

**Backgrounds by location (vary the hex frame to frame inside the family):**
- Concrete wall (home base): `#C8C5BE`, `#BFBCB4`, `#D1CEC6` pale weathered poured concrete with bolt holes, hairline cracks, cracked floor with dark water stains
- City: `#A9ADA8` grey stone, `#B7B3AA` limestone, `#8E938F` overcast street
- Beach: `#B9C2C4` washed sky, `#C9C1B2` pale sand, `#7F9298` flat grey sea

**Palette:** sage `#A7AE9F`, stone `#BDB8AD`, sand `#C9B99A`, olive `#4E5446`, bone white `#E7E3DA`, skin stays warm.

**The one accent:** each series picks ONE color that appears once and only once (one frame, one object). Default accent: signal red `#C8322B` (a resistance band, a shoelace, a sock stripe). Never two accent frames in a row, never the accent on the background.

---

## 4. Light and shadow

**One light source, and you defend it.** Name it, its direction and its quality. Never add fill lights by name.

| Setup | Prompt phrase | Shadow |
|---|---|---|
| Overcast (default) | soft overcast daylight from camera left, gentle falloff across the body | soft, low contrast, shadow side falls a stop and a half |
| Hard side sun | hard low sun raking from frame right at 90 degrees, half the face in shadow | crisp shadow edge, long cast shadow on the wall |
| Top sun (beach, rooftop) | flat high noon sun, slightly underexposed | short dark shadow under the chin and cap brim |
| Direct flash (city night only) | single on-camera flash, direct and close | hard outline shadow on the wall behind him |

Shadow rules: keep detail in the shadows (lifted blacks, never crushed), the cap brim always throws a shadow across the eyes in sun setups, cast shadows on the wall are welcome as a second shape.

---

## 5. Acting, not adjectives

Describe the action and the tension in the body. Never "strong", "elegant", "confident".

M01 pose bank:
- **Leaning:** shoulder blades and the back of the head against the wall, hands loose, one heel lifted, looking just past camera
- **Deep side lunge:** one leg straight out to the side, the other knee bent deep, torso twisted away, arms crossed in a shoulder stretch, looking back over the shoulder
- **Quad pull:** standing on one leg, heel pulled to the glute with one hand, the other hand flat on the wall
- **Wall pike:** seated against the wall, legs straight up the wall, hands gripping the shoes, chin tucked
- **Lacing:** crouched on one heel, retying a shoe, forearm across the knee, eyes on the knot
- **Shake-out:** walking out of frame, shaking the hands loose, mouth exhaling
- **Calf raise:** both hands on the wall, heels up, head dropped between the arms

Expression: caught mid-breath, mouth slightly open or lips pressed, never smiling at camera.

---

## 6. What never enters the frame

People in the background, gym machines, phones, water bottles, text on walls, logos larger than the cap label, props that are not part of the action. Keep this list out of the prompt; it is a casting and composition rule, solved by describing only what IS in frame. An empty frame is one wall, one floor line, and him at the edge or half out of frame.

---

## 7. Grain and post (apply the same to stills and video)

The prompt carries the grain phrase, and post finishes the look so every asset matches. ffmpeg recipe (use for stills, clips and GIFs):

```bash
# grade + grain, 4:5 carousel
ffmpeg -i in.mp4 -vf "scale=1080:1350:force_original_aspect_ratio=increase,crop=1080:1350,\
curves=all='0/0.06 0.5/0.49 1/0.95',eq=saturation=0.78:contrast=0.96,\
colorbalance=rs=-0.03:gs=0.01:bs=0.02:rh=0.02,\
noise=alls=14:allf=t+u,vignette=PI/6" -c:v libx264 -preset veryfast -crf 18 out.mp4
```

- `curves` lifts the blacks to about 6% and pulls whites to 95% (milky film)
- `eq` takes saturation down about a fifth
- `colorbalance` pushes shadows cool green-blue, keeps highlights warm for skin
- `noise ... allf=t` is moving grain; on stills drop `t`
- light vignette only

---

## 8. Edit rhythm (video and GIF)

- **Fast-cut reel:** cuts every 6 to 10 frames at 24fps, hard cuts only, no transitions. Alternate scale: wide, detail, wide, portrait. One 18 to 24 frame hold on the best frame before looping.
- **Handheld:** slight handheld drift and a short push-in on the hold. Never gimbal-smooth.
- **Speed:** real time or 1.5x, never slow motion.
- **Stop-motion GIF:** 6 to 8 fps, hold the first and last frame 3x longer, loop clean.
- **Carousel spec:** 1080x1350 (4:5), MP4 H.264 for animated slides, loop length 3 to 8s.

---

## 9. Prompt templates

**Still (generate at 4:5):**
```
[GRADE LOCK]. Background: [location description] [hex]. [LIGHT phrase]. [ACTION from the pose bank, with tension and expression]. [CHARACTER LOCK starting with @your-character]. Wearing [WARDROBE A or B]. [Framing: full body / three-quarter / chest-up / detail], camera at [height]. Shot on Canon EOS-1V, [lens], Kodak Portra 400. High-end unretouched sportswear campaign photography.
```

**Video (Seedance / Kling, image-to-video from an approved still):**
```
[GRADE LOCK]. @your-character [one action, start to end, in one sentence]. Handheld camera, [push-in / drift / static], [lens]. [LIGHT phrase]. Same man, same outfit as the start frame. [duration]s, real-time speed.
```
One action per clip. Cut in the edit, not in the prompt.

---

## 10. Checklist before generating
- Grade lock first, hex on the background
- Character tag plus the character lock in full
- Canon EOS-1V and one lens named
- One light source named with direction
- An action, not an adjective
- Accent color: is this the one frame allowed to have it?
- Nothing in frame that is not part of the action

---

*Athletic Film Editorial is part of the free Art Direction Skills pack by Ponce de León Studio.*
