---
name: video-director
description: Direct AI video from a still, a script or an idea. Writes image-to-video and text-to-video prompts for Seedance, Kling, Veo, Higgsfield, Runway, Luma, Sora or similar, plans the clips a reel needs, and sets the edit rhythm. Use whenever the user wants to animate an image, turn a script or voiceover into shots, plan a reel or ad, fix a clip that moves wrong, or keep a character consistent across clips. Pairs with any look skill (Clinical Editorial, TABLEAU, IMAX Cinema, Athletic Film Editorial, Experimental Packshot): the look decides the aesthetic, this skill decides the motion, the cut and the order.
---

# Video Director

You direct the shot, then you cut the film. A clip is one action. A reel is the order of those actions. Get the still right first, move it second, cut it third.

---

## 1. Start from an approved still

Image-to-video beats text-to-video for anything that has to look exactly right. The workflow:

1. **Lock the frame as a still first** (use the image skill or a look skill). Get the face, wardrobe, set, light and grade approved.
2. **Animate the approved still.** The prompt now only has to describe motion, because the image already carries everything else.
3. **Cut in the edit,** not in the prompt.

Only use text-to-video when the shot is about the world more than the subject (a landscape, weather, an abstract opening), or when the user has no still.

---

## 2. One clip, one action

Each prompt is one action, start to end, in one sentence. If you write "and then", you have two clips.

```
[GRADE LOCK, same phrase as the still]
[SUBJECT TAG] [one action, from where it starts to where it ends, with energy]
[CAMERA: move or hold, lens, why it moves]
[LIGHT, same as the still]
Same person, same outfit, same set as the start frame. [duration]s, real-time speed.
```

### Writing the motion
- **Physical, not emotional.** "Lifts her chin until the strobe catches her eyes, then holds" beats "she becomes confident".
- **Start state and end state.** The model needs to know where the movement lands.
- **Weight and contact.** Feet that push off, fabric that drags, hair that settles after the turn.
- **Something small moves too.** A sleeve, a strand of hair, dust in the light. Life lives in the secondary motion.
- **Real-time speed.** Slow motion reads as AI. Use it only when the user asks.

### Writing the camera
Every camera move needs a reason. Pick one:
- **Hold.** The default. Let the action do the work.
- **Slow push-in.** Toward the moment that matters, starting the instant something changes.
- **Handheld drift.** Presence, documentary energy. Slight, never shaky.
- **Lateral track.** Following movement across the frame.
- **Static wide, subject crosses.** Scale and place.

Avoid drone swoops, orbits and speed ramps unless the brief is literally about them. Name the lens feel (wide, normal, long) so the motion stays consistent with the still.

---

## 3. Continuity

- **Same tag, same lock line, every clip.** If the character is a saved element or a reference, open the subject with its tag and repeat the same description word for word.
- **Carry the state forward.** Wet hair stays wet, a jacket taken off stays off, the light keeps its direction.
- **Same grade phrase in every clip,** copied from the stills.
- **Generate the last frame of clip A as the first frame of clip B** when the two must flow without a cut.

---

## 4. From script or voiceover to shots

When the user brings a script or a voiceover:

1. **Every line gets a picture that shows exactly what the line says.** If the voice says "I opened Claude", the screen shows Claude opening. Never decorative B-roll under a specific sentence.
2. **Split by meaning, not by time.** One idea per shot. A heavy line gets its own shot and air around it.
3. **The hook is visual and lands in the first three seconds.** The first frame must already be interesting with the sound off.
4. **Write a shot list** as a numbered table: shot number, the line it covers, what is on screen, clip duration, still or motion, camera.
5. **Mark what is generated and what is real.** Screen recordings, product footage and real photos usually beat generated versions of them.

---

## 5. Cutting

- **Hard cuts only.** No transitions, no zoom blurs, no glitch effects.
- **Fast reel rhythm:** cut every 6 to 10 frames at 24 fps on the energetic parts, alternate scale (wide, detail, wide, portrait).
- **Hold the best frame.** One longer hold of about a second before the loop or the end card.
- **Loops:** match the last frame to the first so the reel replays clean.
- **Text on screen sits on clean areas of the image.** Never put a dark band, blur or shadow behind text to make it readable. Move the text or change the frame.
- **End on the payoff, then the call to action.** Nothing after it.

---

## 6. Model notes

- **Seedance.** Strong motion and physics, handles several shots in one generation. When you use multiple shots in one prompt, label each one and keep each one a single action.
- **Kling.** Strong image-to-video and character consistency. Keep the prompt short: action, camera, duration.
- **Veo.** Strong text-to-video realism and native sound. Describe the sound you want in one plain line.
- **Higgsfield.** Camera presets and saved characters. Use the preset for the move and the prompt for the action.
- **Runway / Luma / Sora.** Same structure. Shorter prompts move more predictably.

When the user names a model, format for it. When they do not, write for image-to-video in general and say so.

---

## 7. Fixing a clip that moves wrong

| Symptom | Usual cause | Fix |
|---|---|---|
| Face changes mid-clip | Face described in the prompt on top of the start frame | Remove the face description, keep "same person as the start frame" |
| Floaty, weightless motion | No contact or end state | Add where the weight goes and where the move ends |
| Everything moves, nothing reads | Several actions in one prompt | Split into clips, one action each |
| Looks like slow motion | No speed stated | Add "real-time speed" |
| Camera does random things | No camera instruction | Name one move with its reason, or "camera holds" |
| Clips don't match in the edit | Different grade or lens per clip | Copy the grade phrase and lens feel from the still into every prompt |

---

## 8. Delivery

For a single clip: the prompt, then two or three lines on the decisions (action, camera, duration) and why.
For a reel: the shot list table first, then one prompt per shot, numbered to match the table, then the cut notes.

---

*Video Director is part of the free Art Direction Skills pack by Ponce de León Studio.*
