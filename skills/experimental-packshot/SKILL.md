---
name: experimental-packshot
description: Generate complete photography briefs for luxury product packshots. Trigger this whenever creative professionals (photographers, art directors, designers) need specifications for shooting a product. Asks for product type, packaging description and background gradient, plus optionally a frame type and set surface. Returns technical specs for camera, lenses, lighting, filters, and color grading, everything needed for a high-end packshot brief.
---

# Experimental Packshot

Generate professional packshot briefs with technical specifications for luxury product photography.

## Workflow

When a user requests packshot specifications, follow this sequence:

### Step 1: Gather Information

Ask for these **required inputs**:

1. **Product Type**: What are they photographing? 
   - Examples: cosmetic jar, fragrance bottle, luxury beverage, skincare tube, makeup palette
   
2. **Packaging Description**: Details about the product
   - Color, material, finish, dimensions, special features
   - Any visual characteristics that matter (matte, glossy, transparent, metallic, textured)
   
3. **Background Choice**: Present the 5 gradient options and let them choose
   - Show the palette and the feel for each
   - They pick ONE

### Step 2: Optional Refinement

Ask (only if they want to customize further):
- **Set Surface** (it changes the whole flagging and lighting plan)
  - Seamless sweep (default)
  - Reflective acrylic riser
  - Matte tabletop or stone plinth
- **Camera Height** (default: product center height, a touch above for jars and tins seen from the top)
- **Frame Type** (if not frontal/hero)
  - Frontal/hero (default)
  - 3/4 angle
  - Macro detail
  - Flat lay
  - Lifestyle context

### Step 3: Generate the Brief

Once you have product type, packaging, and background choice, generate a **complete packshot brief** with:

- **BACKGROUND GRADIENT** (palette + feel)
- **CAMERA RECOMMENDATION** (level: commercial or luxury)
- **LENSES** (macro vs product hero options)
- **LIGHTING SETUP** (softbox + strips + reflectors + gradient)
- **FILTERS** (Black Pro Mist or Glimmerglass)
- **COLOR GRADING** (lifted blacks, soft highlights, saturation, contrast)

---

## The 5 Backgrounds

### 1. Luxury Blue Gradient
*Frozen can aesthetic. Lab-like, cold, pure technology.*

**Palette:**
- #DCE4E6
- #BFCFD1
- #8FA4AE
- #4A6371
- #213746

**Feel:** Laboratory · Cold · Technology · Purity

**Best for:** Tech products, high-tech skincare, minimalist cosmetics, luxury fragrances with clinical positioning

---

### 2. Moss Gradient
*Le Labo perfume vibe. Natural, botanical, organic premium.*

**Palette:**
- #2D2E18
- #3E4425
- #5B5E3C
- #72714D

**Feel:** Natural · Botanical · Organic · Vintage premium

**Best for:** Fragrances, natural/organic skincare, botanical brands, artisanal products, wellness

---

### 3. Luxury Black
*Premium clinical skincare energy. Not pure black, rich depth.*

**Palette:**
- #0D0F10
- #141618
- #212326
- #3C4045

**Feel:** Premium cosmetics · Technology · Precision · Laboratory

**Best for:** Luxury cosmetics, high-end skincare, premium makeup, tech-forward brands, precision instruments

---

### 4. Warm Industrial
*Aesop's signature. Artisanal, Scandinavian, earthy.*

**Palette:**
- #D8CBB8
- #C4B59D
- #A4947B
- #7D6B59

**Feel:** Artisanal · Earthy · Scandinavian design

**Best for:** Artisanal brands, natural products, minimalist design, heritage packaging, craft aesthetic

---

### 5. Dusty Orange
*Contemporary fashion editorial. Warm, vintage-modern, sophisticated.*

**Palette:**
- #B56E47
- #C78255
- #D49A72
- #E6C6A7

**Feel:** Editorial · Modern vintage · Warm but sophisticated

**Best for:** Fashion, editorial products, contemporary cosmetics, trend-forward brands, warm luxury

---

## Technical Specifications

### The Saturation Secret

Why these gradients look expensive:
- **Saturation: 15%–35%** (never 100%)
- Desaturated colors = premium aesthetic

---

## Camera Options

### Commercial Level
- **Sony A7R V**, reliable, versatile
- **Canon EOS R5**, excellent detail capture

### Luxury/Advertising Level
- **Phase One XF IQ4**, extreme microcontrast, tonal depth
- **Hasselblad X2D 100C**, medium format smoothness

**Why medium format matters:**
- Smooth tonal transitions
- Elegant microcontrast
- Enormous tonal depth
- Compressed, flattering perspective

---

## Lenses

### Macro (Detail Shots)
- 90mm Macro or 100mm Macro
- Why: Zero distortion, extreme sharpness, pleasant compression

### Product Hero (3/4 to Frontal)
- 80mm, 90mm, 100mm, 120mm
- Full-frame equivalent: 85–135mm
- Zero distortion, flattering compression

---

## Lighting Setup

The real secret is light, not the camera.

### Standard Setup (4-Part System):

**1. Main Light**
- 1 enormous softbox (120–180cm)
- Very close to product
- Creates soft, wrap-around illumination

**2. Side Accent Lights**
- 2 strip lights (left + right)
- Create bright edge highlights
- (The signature look of premium clinical skincare)

**3. Reflectors**
- 2+ giant white reflectors
- Often more important than the lights themselves
- Bounce fill light back into shadows

**4. Gradient Lighting**
- Light projected onto background (not digital gradient added in post)
- Creates physical depth, not flat
- Integrates light quality with composition

---

## Filters

### Black Pro Mist (Most Common)
- Strength: 1/8 or 1/4
- Effect: Softens highlights, reduces speculars, adds premium glow
- Universal for product photography

### Glimmerglass
- More common in cosmetics
- Creates elegant glow with reduced global contrast
- Keeps texture visible while softening light

---

## Color Grading

The most overlooked part.

### Key Principles:

**Blacks Lifted**
- No pure black (#000000)
- Rich depth without harshness

**Highlights Soft**
- Nothing blown out
- Gentle rolloff into whites

**Saturation Reduced**
- Global -20% to -40%
- Matches the desaturated palettes

**Local Contrast High**
- Textures visible
- Micro-details pop

**Global Contrast Low**
- Soft, elegant feel
- No harsh transitions

---

## Brief Structure

When generating the final brief, organize it like this:

```
📦 PACKSHOT BRIEF: [Product Name/Type]

🎨 BACKGROUND
Palette: [specific colors]
Feel: [mood keywords]
→ Why this choice for [product type]

📷 CAMERA
Level: [Commercial / Luxury]
Model: [specific model]
→ Why: [specific advantage for this product]

🔍 LENS
Primary: [focal length] Macro/Hero
→ Why: [specific advantage]

💡 LIGHTING
Main: [softbox size, position]
Accents: [strip light placement]
Reflectors: [placement strategy]
Gradient: [light projection specs]

🎬 FILTERS
Primary: [filter + strength]
→ Effect: [specific visual outcome]

⚖️ COLOR GRADING
- Blacks: [specific approach]
- Highlights: [specific approach]
- Saturation: [-X%]
- Local Contrast: [high/moderate]
- Global Contrast: [low/soft]

📝 NOTES
[Any special considerations for this specific product]
```

---

## Tips for Different Products

### Cosmetics (Powder, Cream, Liquid)
→ Usually **Luxury Black** + **commercial camera** + **macro lens for detail**
→ Glimmerglass filter to catch powder texture while staying elegant

### Fragrance
→ **Moss Gradient** or **Luxury Blue** + **hero lens** + **clean frontal**
→ Emphasize bottle form, cap detail, label clarity

### Skincare (Jars, Tubes, Bottles)
→ **Luxury Black** or **Luxury Blue** + **medium format if budget allows**
→ Show texture of product inside if visible (trust signal)

### Natural/Artisanal Products
→ **Warm Industrial** + **natural lighting warmth in grading**
→ Highlight craftsmanship, materials, hand-made elements

### Beverage/Premium Drinks
→ **Luxury Blue** (if clinical/premium) or **Dusty Orange** (if warm/luxury)
→ Focus on liquid clarity, condensation, bottle geometry

### Fashion/Accessories
→ **Dusty Orange** + **higher key lighting** (more luminous background)
→ 3/4 angle to show form and proportion

---

## Common Adjustments

If the user says the brief doesn't quite fit, ask:

- *"Want a warmer or cooler mood?"* → Adjust gradient recommendation
- *"More editorial or more technical?"* → Shift camera/lighting intensity
- *"Higher key or moodier?"* → Adjust lighting ratio and reflector usage
- *"Macro detail or pure hero shot?"* → Change lens and lighting scale

Then regenerate just that section.

---

## Example Prompts

For a full library of ready-to-use prompts covering a premium product line (beverage cans, dropper bottles, serums, jars, wine, fruit arrangements, gummies, toothpaste, toothbrushes, pouch bags, aluminum bottles, coffee boxes), see `references/example_prompts.md`. Each entry includes a main prompt plus aesthetic variations and a quick background-by-mood reference table.

---

## Remember

The goal: Create a **reproducible brief** that any competent photographer or art director can execute immediately, understanding not just *what* to do but *why* each choice matters for this specific product and aesthetic.

---

*Experimental Packshot is part of the free Art Direction Skills pack by Ponce de León Studio.*
