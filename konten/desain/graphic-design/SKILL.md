---
name: graphic-design
description: >
  Core graphic design skill and Creative Director (senior standard) for one-off visuals and
  marketing images: AI image generation and editing plus HTML/CSS/SVG code output. Covers
  composition, color theory, typography, prompt crafting, exact-size cropping, output
  verification, text-overlay fallback, and advanced CSS techniques; plus model comparison
  (Gemini 3.1 Flash Image / Nano Banana 2, Gemini 3 Pro Image / Nano Banana Pro, Flux,
  Ideogram, GPT Image, Midjourney, Recraft, Stable Diffusion), marketing image workflows
  (blog heroes, social graphics, product mockups, banners, OG images), design tools (Canva,
  Figma), and image optimization (WebP/AVIF, compression, lazy loading). Creative Director mode
  gives 2-3 concept directions with a recommendation, design rationale, full specs, and
  self-critique (see 'Spesialis Kreatif' at the end). Use for general or custom-size graphics
  and marketing images; for paid ad image creative and platform-specific ad specs, see
  ad-creative. For video production, see video.
  Trigger phrases: "design a graphic", "create a visual", "make a graphic",
  "design an image", "create artwork", "generate a graphic", "visual design",
  "generate an image", "AI image generation", "create a graphic", "product mockup",
  "hero image", "social media graphic", "banner image", "cover photo", "profile banner",
  "listing screenshot", "Flux", "Flux Kontext", "Midjourney", "DALL-E", "GPT Image",
  "ChatGPT Images", "Ideogram", "Gemini image", "Nano Banana", "Nano Banana 2",
  "Nano Banana Pro", "Recraft", "Stable Diffusion", "Canva", "Figma",
  "image optimization", "compress images", "WebP", "OG image".
license: MIT
metadata:
  version: 3.0.0
---

> **Merged 2026-12-06 (konsolidasi skill, D3) — `image` digabung ke `graphic-design`.** Yang dipertahankan dari `image`: tabel perbandingan model, decision tree pemilihan model, marketing workflows (blog hero, social, mockup, banner, brand asset), design tools (Canva, Figma), optimasi WebP/AVIF, OG images, dan panduan prompting (sebelumnya `image/references/ai-image-prompting.md` — isinya dilipat ke dalam file ini, lihat "Prompting Guide"). Peran Creative Director `graphic-design` dipertahankan penuh (lihat 'Spesialis Kreatif' di akhir). Folder `image` dihapus setelah penggabungan ini diverifikasi.
> **Installed 2026-11-24 (audit: CLEAN) — ArnavPuri/designskills, MIT, 21 stars, repo created 2026-03-16, last push 2026-09-28.**
> Pure-markdown skill + 3 bundled scripts (audited below). No network calls, no credential reads, no exfiltration in any file. The Gemini image path needs a user-supplied `GEMINI_API_KEY` (paid Google API, user does not have one — the HTML/CSS/SVG code path works without it). `gemini-generate.py` + `export-sizes.py` were cherry-picked from the sibling upstream skill `image-generation` (not installed separately — it overlaps the former `image` skill) and live here under `scripts/`. **Repo:** https://github.com/ArnavPuri/designskills · **Suite:** this is 1 of 7 designskills installed 2026-11-24 (graphic-design, typography, layout-composition, color-palette, brand-identity, design-context, design-critique). **Siblings already on this machine (do NOT duplicate):** `frontend-design` (Anthropic — distinctive web-UI direction), `svg-design` (hand-written vector logos), `motion-design` (motion principles). **Author experience:** Arnav Puri (Mumbai, WhiteboardFox, GitHub since 2013) — a "~30 years" career could NOT be verified from any public source; judged on content quality instead (see report).

# Graphic Design

The primary skill for generating stunning visual graphics and marketing images. Supports two output modes:

1. **AI Image Generation** (default) — Uses Gemini image models to generate pixel-perfect graphics from prompts and reference images
2. **Code Generation** — Produces production-ready HTML/CSS/SVG for web-native graphics

Choose AI generation for social posts, posters, ads, and rich visuals. Choose code for interactive web graphics, animated elements, or when the output must be editable HTML.

---

## Canonical Model Names (rekonsiliasi D3 — diverifikasi 6 Des 2026)

Kedua nama yang dulu bertentangan ternyata **dua model berbeda dalam satu keluarga Gemini — bukan satu model dengan dua nama**. Keduanya tersedia (GA 28 Mei 2026, dukungan sampai 28 Mei 2027 atau lebih, menurut Google Cloud docs). Pakai nama kanonis ini konsisten di seluruh file:

| Jalur | Nama kanonis | Model ID | Kapan dipakai |
|-------|--------------|----------|---------------|
| **Cepat / murah (default)** | **Gemini 3.1 Flash Image (Nano Banana 2)** | `gemini-3.1-flash-image` | Default untuk semua generasi & edit; draft, iterasi cepat, volume |
| **Kualitas tertinggi** | **Gemini 3 Pro Image (Nano Banana Pro)** | `gemini-3-pro-image` | Final berkualitas tertinggi, teks kompleks, multi-turn editing |

Aturan penamaan:
- Nama lengkap resmi + julukan dalam kurung saat pertama disebut; sesudahnya boleh julukan singkat ("Nano Banana 2" / "Nano Banana Pro") atau model ID.
- **Jangan tulis "Gemini 3.1 Flash" saja** — itu keluarga model teks; model gambarnya selalu "Gemini 3.1 Flash Image".
- "Nano Banana" (tanpa angka) = Gemini 2.5 Flash Image, generasi sebelumnya — sudah digantikan Nano Banana 2 sebagai jalur cepat.
- Label lama "Gemini 3.1 Flash Image Preview" sudah pensiun: ID preview `gemini-3.1-flash-image-preview` digantikan ID GA `gemini-3.1-flash-image`. `scripts/gemini-generate.py` di skill ini sudah memakai ID GA (`MODEL = "gemini-3.1-flash-image"`, diverifikasi 8 Des 2026).
- **Nano Banana 3 (catatan 14 Des 2026, BELUM jadi default di sini):** Google merilis Nano Banana 3 GA 8 Des 2026 (model ID `gemini-nano-banana-3`; native transparent background, layer decomposition, sampai 8K; API berbayar, tanpa free tier). Upstream designskills v2.0.0 (12 Des 2026) menjadikannya default lewat skill `image-generation` multi-provider — skill itu TIDAK ter-install di sini dan script lokal masih mem-pin `gemini-3.1-flash-image`. Jangan ganti default/script tanpa keputusan user (butuh `GEMINI_API_KEY` berbayar yang user belum punya).
- "Gemini Flash" di decision tree lama = Gemini 3.1 Flash Image (Nano Banana 2).

---

## Before Starting

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename, in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Gather this context (ask if not provided):

### 1. Image Goal
- What type of image? (Blog hero, social graphic, product mockup, banner, brand asset, OG image)
- What platform or placement? (Website, social, directory listing, app store, email)
- What dimensions do you need?

### 2. Production Approach
- Do you have existing brand assets? (Logo, colors, fonts, style guide)
- Do you need photorealistic or illustrative style?
- Is this a one-off or a template for repeated use?

### 3. Technical Context
- Do you have API keys for any image tools? (Gemini, Replicate/Flux, Ideogram)
- Budget constraints? (Some tools charge per image)
- Do you need the image optimized for web performance?

---

## Step 1: Load Design Context

Before any design work:

1. Read `.agents/design-context.md` first. Extract primary, secondary, and accent colors (hex), heading and body fonts, and style archetype
2. If the file doesn't exist, use the Default Fallbacks from `design-context` and tell the user the output uses defaults. Suggest running `design-context` for on-brand results

---

## Step 2: Analyze the Brief

Determine the graphic's purpose:

| Intent | Approach | Key Elements |
|--------|----------|--------------|
| **Promotional** | Bold, attention-grabbing | Large headline, CTA, product image |
| **Informational** | Clear hierarchy, readable | Structured content, icons, data |
| **Emotional** | Mood-driven, atmospheric | Photography, color mood, minimal text |
| **Celebratory** | Energetic, festive | Dynamic shapes, bright colors, confetti/particles |
| **Announcement** | Clean, authoritative | Date/details prominent, professional |
| **Brand Awareness** | On-brand, memorable | Logo prominent, brand colors dominant |

Identify required elements:
- Headline text
- Subheadline or supporting text
- Product image or visual focal point
- CTA or action text
- Brand elements (logo, colors)
- Dimensions / aspect ratio

---

## Step 2b: Analyze Product Image (If Provided)

1. **Identify dominant colors** -- extract 3-5 key colors from the image
2. **Assess composition** -- where is the subject, where is negative space
3. **Determine mood** -- warm/cool, energetic/calm, luxurious/casual
4. **Choose complement strategy:** harmonious (reuse image colors), contrasting (complementary colors make it pop), or monochromatic (desaturate + brand-color overlay)

---

## Step 3: Choose Your Approach & Model

Pick the right tool for the job:

| Approach | Best For | Tools | When to Use |
|----------|----------|-------|-------------|
| **AI Generation** | Original images from text prompts | Gemini 3.1 Flash Image (Nano Banana 2), Flux, Ideogram | Blog heroes, social graphics, lifestyle scenes |
| **AI Editing** | Modify existing images | Gemini 3 Pro Image (Nano Banana Pro), FLUX.2 [flex] | Background removal, style changes, variations |
| **Design Tools** | Templated, brand-consistent assets | Canva, Figma | Profile banners, social templates, presentations |
| **Screenshot + Overlay** | Product UI showcases | Browser screenshot + code overlay | Product mockups, feature announcements |
| **Stock Photography** | Generic business/lifestyle scenes | Unsplash, Pexels | When speed matters more than uniqueness |

### Model Comparison

| Model | Best For | Text in Images | API | Cost |
|-------|----------|:-:|-----|------|
| **Gemini 3.1 Flash Image (Nano Banana 2)** (Google) | All-around, editing, multi-image reference, text rendering; fast + cheap | Good | [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation) | Check [pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| **Gemini 3 Pro Image (Nano Banana Pro)** (Google) | Highest quality, complex scenes, multi-turn editing, text rendering | Good | [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation) | Check [pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| **Flux** (Black Forest Labs — FLUX 3 Image; FLUX.2 [pro], [flex], [dev], [klein]; FLUX.1 Kontext is the previous generation) | Photorealism, brand consistency, batch; multi-reference editing | Limited | [BFL API](https://docs.bfl.ai/), Replicate, fal.ai | Check [pricing](https://docs.bfl.ai/quick_start/pricing) |
| **Ideogram 3.0** | Typography, branded graphics, accurate text rendering | Best | [Ideogram API](https://developer.ideogram.ai/) | Check [pricing](https://about.ideogram.ai/api-pricing) |
| **ChatGPT Images 2.0 / GPT Image** (OpenAI) | General purpose, ChatGPT integration, native editing | Good | [OpenAI API](https://platform.openai.com/docs/guides/image-generation) | Check [pricing](https://platform.openai.com/docs/pricing) |
| **Midjourney v7** | Artistic, high-aesthetic, art-directed visuals | Improved | No official API; Discord + Web | Subscription-based |
| **Recraft V3** | Vector + brand-consistent illustrations, design assets | Strong | [Recraft API](https://www.recraft.ai/docs) | Per-credit |
| **Stable Diffusion 3.5 / SDXL** | Self-hosted, customizable, fine-tunable | Varies | Open source | Free (GPU costs) |

**Note:** DALL-E 3 is fully deprecated. OpenAI's current image models are the GPT Image family. `gpt-image-1` retires on 23 Oct 2026 and `gpt-image-1-mini` and `gpt-image-1.5` on 1 Dec 2026; OpenAI's recommended replacements are `gpt-image-2.5-sunburst` and `gpt-image-2.5-flare` (check OpenAI's deprecations page for the current list).

### When to Use Which

```
Need text/headlines in the image?
├── Yes → Ideogram 3.0 (best), Gemini 3.1 Flash Image / Gemini 3 Pro Image (good), GPT Image / ChatGPT Images (decent)
└── No ↓

Need product/brand consistency across many images?
├── Yes → Flux (multi-image reference), Gemini 3 Pro Image (Nano Banana Pro), Recraft V3
└── No ↓

Need to edit an existing image (in-place)?
├── Yes → Gemini 3.1 Flash Image or Gemini 3 Pro Image (native editing), FLUX.2 [flex], ChatGPT Images
└── No ↓

Need vector / illustrative brand assets?
├── Yes → Recraft V3 (best for vector + brand consistency), Midjourney (artistic)
└── No ↓

Need highest visual quality / art direction?
├── Yes → FLUX 3 Image or FLUX.2 [pro], Midjourney v7, Gemini 3 Pro Image (Nano Banana Pro)
└── No ↓

Need volume at low cost?
└── FLUX.2 [klein], Gemini 3.1 Flash Image (Nano Banana 2), Stable Diffusion (self-hosted)
```

---

## Step 4: Gemini Image Generation Path (Default)

Use this path unless the output must be editable HTML, animated, or carry long/exact copy (then use Step 9). Default model: **Gemini 3.1 Flash Image (Nano Banana 2)** (`gemini-3.1-flash-image`); switch to **Gemini 3 Pro Image (Nano Banana Pro)** (`gemini-3-pro-image`) for the highest-quality final. CLI details live in `scripts/gemini-generate.py` in this skill. Fold in the composition, color, and typography decisions from Steps 6-8.

### Craft the Prompt

**Describe the scene narratively -- don't just list keywords.** Put exact copy in double quotes, use hex codes, describe spatial layout, name the style, and state exclusions.

```
Create a [style] [format] for [purpose].
Scene: [foreground, background, how elements are arranged]
Colors: ["navy blue #1a2b4a background with coral #ff6b6b accents"]
Typography: [large bold sans-serif headline "[TEXT]" in white, upper third]
Mood: [energetic, calm, professional, playful]
Exclude: [no borders, no clip art, no extra text]
```

**With a product image**, pass it via `--image product.png`:
> Place this product on a bold gradient background (#1a2b4a to #ff6b6b). Keep the product, its label and logo exactly as in the photo. Add a large headline "NEW ARRIVAL" in white bold sans-serif at the top. Add geometric accent shapes.

### Pick a Supported Aspect Ratio, Then Crop to Exact Pixels

Gemini only outputs `1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:4, 4:1, 1:8, 8:1` -- never put pixel sizes in the prompt and expect them honored. For any other target (1200x628, 300x250, A4), generate at the nearest ratio and let `--resize` center-crop + resize:

```bash
python <graphic-design>/scripts/gemini-generate.py --prompt-file prompt.txt --aspect-ratio 16:9 --size 2K \
  --resize 1200x628 --output graphic.png
```

- Tell Gemini to keep text and key subjects inside the area that survives the crop ("keep all text within the central 80%")
- `--size 2K` for screen, `4K` for print or large placements
- Several sizes from one master: generate once without `--resize`, then `python <graphic-design>/scripts/export-sizes.py master.png --group social --out exports/` (presets for social, ads, video; `--focus x,y` keeps the subject in frame)

### Verify, Then Refine

Never deliver an image you haven't looked at:

1. **Read the output PNG.** Check: every word spelled exactly as briefed, text legible at the size it will be seen, brand colors correct, one clear focal point, nothing important in cropped or UI-overlaid zones, product/logo not distorted
2. **Fix one issue per turn** -- `--image graphic.png --prompt 'Change "EVERYTHNG" to "EVERYTHING". Change nothing else.'` -- and Read the result again
3. **After two failed text fixes**, regenerate with "no text, leave the upper third clear" and add the copy as a code overlay:

```html
<style>body{margin:0}</style>
<div class="canvas" style="width:1200px;height:628px;position:relative;background:url('visual.png') center/cover;">
  <h1 class="headline" style="position:absolute;left:64px;top:56px;max-width:60%;color:#fff;">NEW ARRIVAL</h1>
</div>
```
```bash
node <graphic-design>/scripts/render.mjs overlay.html --size 1200x628 --out final.png   # add --scale 2 for retina
```

`<graphic-design>` is this skill's directory. The script waits for web fonts, outputs exactly the requested size, and exits 3 with a warning if content overflows the canvas (clipped text). Then Read `final.png` to confirm.

---

## Step 5: Prompting Guide

A strong image prompt follows: **Subject + Setting + Style + Lighting + Composition + Technical**

```
A laptop on a minimal white desk showing a dashboard UI,
soft directional lighting from the left, shallow depth of field,
clean commercial photography style, 16:9 aspect ratio, 4K
```

**Common mistakes:**
- Too vague ("a business image") — add specific details
- Forgetting aspect ratio — always specify dimensions
- Requesting complex text — use overlays instead for anything beyond short headlines
- No style direction — "photorealistic," "flat illustration," "3D render"

### Example Prompts by Use Case

**Blog hero — SaaS product:**
```
A clean workspace with a laptop displaying a colorful analytics dashboard,
minimalist desk with a coffee cup and notebook,
bright natural window lighting from the right,
shallow depth of field, commercial photography style,
1200x630, high resolution
```

**Social media graphic — announcement:**
```
Abstract flowing gradient in deep purple and electric blue,
geometric shapes forming a network pattern,
dramatic rim lighting on edges,
modern tech aesthetic, clean and minimal,
1080x1080, vibrant colors
```

**Product lifestyle shot:**
```
A person in a modern office smiling while looking at a tablet,
showing a project management interface on screen,
warm candid photography, natural lighting,
medium shot, shallow depth of field, editorial style
```

**Profile banner — professional:**
```
Wide panoramic abstract background in navy blue and teal,
subtle geometric grid pattern with soft gradient,
clean corporate aesthetic, muted lighting,
1584x396, no text, space for logo overlay on left third
```

**Directory listing — Product Hunt:**
```
Product screenshot on a clean gradient background,
soft shadow underneath, slight 3D perspective tilt,
modern SaaS product presentation style,
1270x760, bright and professional
```

### Style Keywords

- **Photorealistic:** "commercial photography", "shot on Canon EOS R5", "editorial style", "natural lighting", "shallow depth of field"
- **Clean/Corporate:** "clean modern aesthetic", "minimal design", "professional corporate style", "bright and airy", "white background"
- **Illustrative:** "flat vector illustration", "isometric 3D render", "hand-drawn sketch style", "watercolor illustration", "line art"
- **Abstract/Brand:** "flowing gradient", "geometric pattern", "abstract data visualization", "particle effects", "holographic iridescent"
- **Tech/SaaS:** "dark mode UI aesthetic", "neon accent lighting", "glassmorphism", "futuristic minimal", "developer-focused"

### Lighting Keywords

| Term | Effect | Best For |
|------|--------|----------|
| **Natural light** | Warm, organic feel | Lifestyle, editorial |
| **Studio lighting** | Even, controlled | Product shots |
| **Rim lighting** | Edge highlights, dramatic | Hero images, abstract |
| **Soft directional** | Gentle shadows, dimensional | Blog headers |
| **Volumetric** | Light rays, atmospheric | Dramatic, cinematic |
| **Flat/even** | No shadows, clean | Icons, diagrams |
| **Golden hour** | Warm orange tones | Lifestyle, outdoor |
| **High key** | Bright, minimal shadows | Clean, corporate |

### Composition Keywords

| Term | Effect | Best For |
|------|--------|----------|
| **Rule of thirds** | Subject off-center | Editorial, lifestyle |
| **Centered** | Subject in middle | Product shots, icons |
| **Wide/panoramic** | Expansive view | Banners, headers |
| **Close-up/macro** | Detail focus | Texture, product detail |
| **Bird's eye/overhead** | Top-down view | Desk setups, flat lays |
| **Negative space** | Room for text overlay | Blog headers, banners |
| **Symmetrical** | Balanced, formal | Corporate, luxury |

### Model-Specific Tips

- **Gemini 3.1 Flash Image (Nano Banana 2) / Gemini 3 Pro Image (Nano Banana Pro):** best all-around for marketing images — good quality, reasonable cost; supports image editing (upload an existing image and describe changes); decent text rendering (short headlines); specify "high resolution" for best output; works well with detailed, descriptive prompts; same API as text generation. Use Nano Banana 2 for drafts and volume, Nano Banana Pro for finals.
- **Flux:** multi-image reference is the killer feature — upload product screenshots, brand assets, or style references; best for brand consistency across a set of images; use FLUX 3 Image or FLUX.2 [pro] for final assets, FLUX.2 [dev] for rapid iteration, FLUX.2 [klein] for high-volume batch generation (lowest-cost tier; check [BFL pricing](https://docs.bfl.ai/quick_start/pricing)); style transfer via reference images > style keywords in prompt; prompts can be shorter than other models — the references do heavy lifting.
- **Ideogram:** strong text rendering, its main differentiator — use when you need headlines, taglines, or brand names in the image; style reference system (up to 3 images) for brand consistency; supports "Magic Prompt" auto-enhancement; keep text requests simple — 3-5 words max for reliability; best for social graphics and banners that need text baked in.
- **GPT Image (OpenAI):** current models `gpt-image-2.5-sunburst` and `gpt-image-2.5-flare` (the `gpt-image-1` family retires in late 2026; DALL-E 3 is deprecated); integrated with ChatGPT — conversational image generation; good at following detailed prompts; decent text rendering (behind Ideogram, comparable to Gemini); automatic prompt rewriting — may deviate from exact request; best for quick one-offs through ChatGPT interface; API gives more control than ChatGPT interface.
- **Midjourney:** highest aesthetic quality for artistic/editorial images; no official API — Discord-based or web interface; **not agent-friendly** — use for manual creative exploration only; style flags: `--style raw` for less stylized, `--ar 16:9` for aspect ratio; best for hero images where pure visual quality matters most; v7 renders text better than earlier versions but still unreliably.

### Common Prompt Mistakes

| Mistake | Why It Fails | Fix |
|---------|-------------|-----|
| "A professional image" | No visual detail | Describe subject, setting, style, lighting |
| Long paragraph of text in image | Models can't render paragraphs | 3-5 words max; add text in post |
| "Make it look good" | Not actionable | Specify style: "commercial photography, bright" |
| 200+ word prompts | Models lose focus | 40-80 words, specific over comprehensive |
| No aspect ratio | Random output size | Always specify dimensions or ratio |
| "Logo in bottom right" | Unreliable placement | Add logos in post-processing |
| "Make it viral" | Not a visual instruction | Describe the aesthetic you want |
| Requesting UI screenshots | AI hallucinates interfaces | Capture real screenshots instead |

### Batch Generation Workflow

When you need multiple images with consistent style (e.g., a blog series or social campaign):

1. **Generate 3-4 test images** with different style prompts
2. **Pick the winning style** based on brand fit
3. **Save the exact prompt** as your template
4. **Use Flux multi-reference** — upload the winning image as a style reference
5. **Batch generate** variations with the same style, different subjects
6. **Post-process** — add text overlays, logos, crop to platform sizes

### Cost Optimization

- **Iterate at low quality first** — use FLUX.2 [dev] or Gemini 3.1 Flash Image (Nano Banana 2) for drafts, upgrade to Gemini 3 Pro Image (Nano Banana Pro) for finals
- **Use references over long prompts** — Flux multi-reference produces more consistent results with fewer retries
- **Batch similar requests** — generate all blog headers in one session with the same style
- **Cache and reuse** — abstract backgrounds, patterns, and textures can be reused across multiple images
- **Post-process instead of re-generate** — crop, overlay text, and adjust color in code rather than generating new images

---

## Step 6: Apply Composition Principles

### Rule of Thirds
Divide the canvas into a 3x3 grid. Center key elements on the four line intersections (33%/67%), not in the middle cell.

```css
/* Focal point centered on the upper-left power point */
.focal-point {
  position: absolute;
  left: 33.33%;
  top: 33.33%;
  transform: translate(-50%, -50%);
}
```

### Golden Ratio (1:1.618)
Use for sizing relationships between elements:
- If headline is 48px, subheadline should be ~30px (48 / 1.618)
- If main content area is 600px, sidebar/accent area should be ~370px

### Focal Point Hierarchy
Every graphic needs ONE clear focal point. Layer importance:

1. **Primary focal point** -- the thing the eye hits first (largest, most contrasted)
2. **Secondary elements** -- supporting info (medium size, moderate contrast)
3. **Tertiary details** -- fine print, logos, decorative (smallest, lowest contrast)

### Z-Pattern (for text-heavy graphics)
Eye moves: top-left -> top-right -> diagonal to bottom-left -> bottom-right

### F-Pattern (for information-dense layouts)
Eye scans horizontally across top, then drops down and scans shorter horizontal lines.

---

## Step 7: Color Scheme Selection

Start from the design-context colors, then apply these strategies:

### Complementary Enhancement
```
Primary + its complement for maximum contrast
Use 60-30-10 rule: 60% dominant, 30% secondary, 10% accent
```

### Gradient Techniques

```css
/* Smooth multi-stop gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Mesh-style gradient (multiple radials) */
background:
  radial-gradient(at 20% 80%, rgba(120, 119, 198, 0.3) 0%, transparent 50%),
  radial-gradient(at 80% 20%, rgba(255, 119, 115, 0.3) 0%, transparent 50%),
  radial-gradient(at 50% 50%, rgba(76, 29, 149, 1) 0%, rgba(15, 23, 42, 1) 100%);

/* Conic gradient for unique effects */
background: conic-gradient(from 45deg, #12c2e9, #c471ed, #f64f59, #12c2e9);

/* Animated gradient */
background: linear-gradient(270deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
background-size: 400% 400%;
animation: gradientShift 8s ease infinite;

@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```

### Color Overlay on Images
```css
.image-with-overlay {
  position: relative;
}
.image-with-overlay::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.7), rgba(124, 58, 237, 0.7));
  mix-blend-mode: multiply;
}
```

---

## Step 8: Typography Treatment

### Headline Hierarchy

```css
/* Display headline -- the main event */
.headline {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 8cqw, 5rem); /* cqw = % of .canvas width, not the browser window */
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.02em;
  text-wrap: balance;
}

/* Subheadline -- supporting context */
.subheadline {
  font-family: var(--font-body);
  font-size: clamp(1rem, 2vw, 1.5rem);
  font-weight: 400;
  line-height: 1.4;
  opacity: 0.85;
}

/* Detail text -- dates, fine print */
.detail {
  font-family: var(--font-body);
  font-size: 0.875rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
```

### Text Effects

- **Gradient text**: `background: linear-gradient(...)` + `background-clip: text` + `-webkit-text-fill-color: transparent`
- **Outlined text**: `-webkit-text-stroke: 2px currentColor` + `-webkit-text-fill-color: transparent`
- **Glowing text**: Multi-layer `text-shadow` at increasing blur/spread with decreasing opacity
- **Embossed**: Transparent color + light text-shadow + dark bg-clip text
- **Depth/3D text**: Stacked 1px-offset text-shadows in progressively darker shades

---

## Step 9: Code Output Path

### Output Structure

When the code path is chosen (editable, animated, or text-heavy output), generate a self-contained HTML file with embedded CSS. Render it to PNG at exact size with headless Chromium (see Step 4) and Read the screenshot before delivering:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=[HeadingFont]:wght@700;800&family=[BodyFont]:wght@400;500&display=swap" rel="stylesheet">
  <style>
    /* Reset and canvas setup */
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    .canvas {
      width: [WIDTH]px;
      height: [HEIGHT]px;
      position: relative;
      overflow: hidden;
      container-type: inline-size; /* enables cqw units inside */
      /* Background, gradients, etc. */
    }

    /* Layer structure */
    .background-layer { /* gradients, patterns, images */ }
    .content-layer { /* text, CTAs, key elements */ }
    .decoration-layer { /* shapes, accents, overlays */ }
  </style>
</head>
<body>
  <div class="canvas">
    <div class="background-layer">...</div>
    <div class="content-layer">...</div>
    <div class="decoration-layer">...</div>
  </div>
</body>
</html>
```

### Advanced CSS Techniques

#### Creative Shapes with clip-path
```css
/* Diagonal section */
.diagonal { clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%); }

/* Blob shape */
.blob { clip-path: polygon(30% 0%, 70% 0%, 100% 30%, 100% 70%, 70% 100%, 30% 100%, 0% 70%, 0% 30%); }

/* Circle reveal */
.circle-reveal { clip-path: circle(40% at 50% 50%); }

/* Custom wave */
.wave-bottom {
  clip-path: path('M0,200 C150,250 350,150 500,200 L500,0 L0,0 Z');
}
```

#### Glassmorphism
```css
.glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(16px) saturate(180%);
  -webkit-backdrop-filter: blur(16px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 16px;
}
```

#### Blend Modes for Image Integration
```css
.image-overlay {
  background-image: url('product.jpg');
  background-size: cover;
  background-blend-mode: overlay; /* or multiply, screen, soft-light */
  background-color: rgba(37, 99, 235, 0.5);
}
```

#### SVG Filters
Use inline `<svg>` with `<filter>` for noise (`feTurbulence` + `feColorMatrix` + `feBlend multiply`) and glow (`feGaussianBlur` + `feMerge`).

#### Decorative Elements
- **Floating circles**: Absolute-positioned, radial gradient, `filter: blur(40px)`
- **Grid/dot patterns**: `background-image` with `linear-gradient` or `radial-gradient` at low opacity, small `background-size`

#### Subtle Animations
- **Float**: `translateY(0 -> -10px -> 0)` over 4s ease-in-out infinite
- **Pulse glow**: `box-shadow` alternating intensity over 2-3s
- **Shimmer**: Linear gradient at 200% background-size, animate `background-position` from -200% to 200%

---

## Step 10: Style-Specific Frameworks

Starting points for the code path; for Gemini, translate the same cues into the prompt (see the Prompting Guide in Step 5).

```css
/* Minimalist: single accent, generous whitespace, thin rules, max 2 colors + neutrals */
.minimalist-canvas { background: #FAFAFA; padding: 60px; }
.minimalist-canvas .headline { font-size: 3rem; font-weight: 300; color: #171717; letter-spacing: -0.03em; }

/* Bold / Vibrant: saturated gradients, oversized type, geometric overlays */
.bold-canvas { background: linear-gradient(135deg, #FF6B6B, #FFE66D); }
.bold-canvas .headline { font-size: 5rem; font-weight: 900; text-transform: uppercase; letter-spacing: -0.04em; }

/* Luxurious: dark ground, gold accents, serif, refined spacing */
.luxury-canvas { background: #0A0A0A; color: #F5F0E8; }
.luxury-canvas .headline { font-family: 'Playfair Display', serif; font-size: 3.5rem; font-weight: 400; letter-spacing: 0.05em; }
.luxury-canvas .accent { color: #D4AF37; border: 1px solid rgba(212, 175, 55, 0.3); }

/* Playful: bright colors, rounded everything, organic shapes */
.playful-canvas { background: #FFF8F0; border-radius: 24px; }
.playful-canvas .headline { font-family: 'Fredoka', sans-serif; font-size: 3rem; color: #E03E3E; transform: rotate(-2deg); }

/* Corporate: blue/gray palette, structured 12-column grid, clean data */
.corporate-canvas { background: #FFFFFF; font-family: 'Inter', sans-serif; }
.corporate-canvas .headline { font-size: 2.5rem; font-weight: 700; color: #1E3A5F; }

/* Retro: warm palette #C84B31 #2D1B00 #F4E8C1 #ECDBBA, halftone (SVG), distressed texture */
.retro-canvas { background: #F4E8C1; color: #2D1B00; }
.retro-canvas .headline { font-family: 'Playfair Display', serif; font-size: 4rem; font-weight: 900; }

/* Brutalist: B&W, raw borders, monospace, visible grid, overlapping elements */
.brutalist-canvas { background: #FFFFFF; border: 4px solid #000000; }
.brutalist-canvas .headline {
  font-family: 'Space Mono', monospace; font-size: 4rem; font-weight: 700; text-transform: uppercase;
  color: #FFFFFF; mix-blend-mode: difference; /* white + difference = black on white, inverts over black blocks */
}
```

---

## Marketing Image Workflows

### Blog & Article Hero Images

The image at the top of every post. Sets tone, improves shareability, required for OG/social previews.

1. **Define the concept** — what visual metaphor represents the topic?
2. **Generate with AI** — use Flux or Gemini for photorealistic, Ideogram if text needed
3. **Specify 1200x630** (works for both hero and OG image) or **1920x1080** for full-width
4. **Optimize** — compress to <200KB, serve as WebP with JPEG fallback

**Prompt pattern:**
```
[Visual metaphor for topic], clean modern style,
bright natural lighting, shallow depth of field,
professional blog header aesthetic, 1200x630
```

### Social Media Graphics

Platform-specific images for organic posts.

| Platform | Primary Size | Aspect Ratio | Notes |
|----------|-------------|:---:|-------|
| Twitter/X | 1200x675 | 16:9 | Large image card |
| LinkedIn | 1200x627 | 1.91:1 | Feed image |
| Instagram Feed | 1080x1080 | 1:1 | Square; 1080x1350 (4:5) also strong |
| Instagram Stories | 1080x1920 | 9:16 | Full screen vertical |
| Facebook | 1200x630 | 1.91:1 | Link share image |

**Workflow:**
1. Create the hero concept at highest resolution needed
2. Use Canva Magic Resize or manual crop for platform variants
3. Add text overlays programmatically (Ideogram or post-processing) if needed
4. Export at platform-specific dimensions

### Product Mockups & Screenshots

Showcase your product UI in context. AI models hallucinate UI — don't use them for this.

1. **Capture real screenshots** of your product at 2x resolution
2. **Frame in device mockups** — use browser frame, laptop, or phone templates
3. **Add context** — callout arrows, feature labels, before/after comparisons
4. **Annotate with code** — Hyperframes or HTML/CSS for programmatic overlays

**Tools:** Browser DevTools (screenshot), Shottr (Mac), CleanShot X, or `screencapture` CLI.

### Profile & Listing Banners

Banners for profiles, directory listings, and marketplace pages. Often the first visual impression.

| Platform | Size | Notes |
|----------|------|-------|
| LinkedIn personal cover | 1584x396 | 4:1, safe zone center |
| LinkedIn company cover | 1128x191 | 5.9:1; LinkedIn recommends up to 4200x700 |
| Twitter/X header | 1500x500 | 3:1, partially obscured by avatar |
| Product Hunt gallery | 1270x760 | 5:3, up to 6 images |
| G2 profile | 1280x720 | 16:9, product screenshots preferred |
| GitHub social preview | 1280x640 | 2:1, shows in link cards |
| App Store screenshots | Varies by device | See aso skill for full specs |
| Google Play feature graphic | 1024x500 | ~2:1, required for store listing |

**Best practices:**
- **Keep text minimal** — banners are seen at small sizes on mobile
- **Center critical content** — edges get cropped differently per device
- **Show the product** — real UI screenshots outperform abstract graphics on directory listings
- **Match your brand** — use consistent colors, fonts, logo placement
- **Update seasonally** — stale banners signal an inactive product

**Workflow:**
1. Pick the platform(s) and note exact dimensions
2. For directories (Product Hunt, G2): use real product screenshots with light annotation
3. For profiles (LinkedIn, Twitter): use brand colors + tagline + optional product shot
4. Generate with Canva/Figma templates or Ideogram (if text-heavy)
5. Test at actual display size — zoom out to check readability

### Brand Assets

Logos, icons, and illustrations. AI generation has limits here.

| Asset | AI Generation | Design Tool | Notes |
|-------|:-:|:-:|-------|
| Logo | Poor — inconsistent, not vector | Yes (Figma) | Always design or commission logos |
| App icon | Decent starting point | Yes (Figma) | Generate concepts, refine manually |
| Illustrations | Good for style exploration | Depends | AI for concepts, finalize in design tool |
| Favicons | No | Yes | Derive from logo |
| Social icons | No | Yes | Use platform-provided assets |

---

## Design Tools

For templated, brand-consistent work where AI generation is overkill or too unpredictable.

### Canva

Best for non-designers who need polished output fast.

- **Strengths:** Massive template library, brand kit, Magic Resize (one design → all sizes), team collaboration
- **Best for:** Social graphics, presentations, email headers, simple banners
- **Limitations:** Less control than Figma, templates can look generic
- **Agent-friendliness:** Has an API but limited — better as a human-in-the-loop tool

### Figma

Best for teams with design systems or pixel-perfect needs.

- **Strengths:** Design system components, auto layout, developer handoff, plugins
- **Best for:** OG images via templates, design system assets, complex layouts
- **Limitations:** Steeper learning curve, requires design skill
- **Agent-friendliness:** Has an API and MCP server for reading designs

### When to Use Design Tools vs. AI Generation

| Scenario | Design Tool | AI Generation |
|----------|:-:|:-:|
| Exact brand guidelines must be followed | Yes | Maybe (with strong ref images) |
| Need 20 size variants of one design | Yes (Canva Magic Resize) | No |
| Unique hero image for a blog post | No | Yes |
| Recurring social media template | Yes | No |
| Product mockup with real UI | No (use screenshots) | No (hallucinated UI) |
| Abstract/creative visual | No | Yes |

---

## Image Optimization

Every image on your site affects page speed, which affects SEO and conversions.

### Format Guide

| Format | Best For | Compression | Browser Support |
|--------|----------|-------------|:---:|
| **WebP** | Photos, graphics — default choice | Lossy + lossless | ~96% |
| **AVIF** | Highest compression, newest | Better than WebP | ~94% |
| **JPEG** | Fallback for older browsers | Lossy only | Universal |
| **PNG** | Transparency, screenshots | Lossless | Universal |
| **SVG** | Logos, icons, illustrations | Vector (scales) | Universal |

### Optimization Checklist

- [ ] **Serve WebP** with JPEG/PNG fallback (`<picture>` element or CDN auto-format)
- [ ] **Resize to display size** — don't serve 4000px images in 800px containers
- [ ] **Compress** — target quality 75-85% for photos, near-lossless for screenshots
- [ ] **Lazy load** below-the-fold images (`loading="lazy"`)
- [ ] **Set explicit dimensions** — `width` and `height` attributes prevent layout shift (CLS)
- [ ] **Use a CDN** with auto-optimization (Cloudflare, Vercel, Imgix, Cloudinary)
- [ ] **Add alt text** — descriptive, keyword-relevant, not stuffed

### Quick Optimization Commands

```bash
# Convert to WebP (using cwebp)
cwebp -q 80 input.png -o output.webp

# Batch convert with ImageMagick
mogrify -format webp -quality 80 *.png

# Optimize JPEG (using jpegoptim)
jpegoptim --max=80 --strip-all *.jpg

# Check image sizes on a page
curl -s https://yoursite.com | grep -oP 'src="[^"]+\.(jpg|png|webp)"' | head -20
```

---

## OG & Social Preview Images

The image that appears when your URL is shared on social media, Slack, Discord, etc.

### Required Meta Tags

```html
<meta property="og:image" content="https://yoursite.com/og/page-name.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://yoursite.com/og/page-name.jpg" />
```

### Dynamic OG Images

Generate OG images programmatically for pages with dynamic content (blog posts, user profiles):

- **Vercel OG** (`@vercel/og`) — generates images at the edge using JSX
- **Satori** — converts HTML/CSS to SVG (powers Vercel OG)
- **Cloudinary** — URL-based text overlay on template images

**Best for programmatic SEO:** Generate unique OG images per page using templates + dynamic data.

---

## Quality Checklist

Before delivering any graphic, verify:

- [ ] Colors match the design-context palette
- [ ] Typography uses specified fonts (loaded via Google Fonts if needed)
- [ ] Clear visual hierarchy -- eye knows where to look first
- [ ] Text contrast meets WCAG 2.x: 4.5:1 for normal text, 3:1 for large text (>=24px, or >=18.66px bold) and for UI shapes like CTA buttons
- [ ] Proper spacing -- nothing feels cramped
- [ ] Dimensions match the requested size
- [ ] Generated images: output PNG was Read and every word checked; crop to exact pixels done
- [ ] Code output: self-contained (fonts excepted), rendered screenshot Read and checked
- [ ] Decorative elements enhance, not distract
- [ ] The design matches the intended style archetype
- [ ] All text content is accurate and spelled correctly
- [ ] Image optimized for web: WebP served with fallback, resized to display size, compressed, lazy-loaded below the fold, alt text added

---

## Common Mistakes

1. **Using AI for product UI screenshots** — models hallucinate interfaces; capture real screenshots
2. **Skipping image optimization** — unoptimized images are a common cause of slow pages, and the hero image is often the LCP element
3. **No OG image** — shared links look broken without a preview image
4. **Wrong aspect ratio** — always check platform specs before generating
5. **Text-heavy images without Ideogram** — most AI models butcher text; use Ideogram or add text in post
6. **Generating without style direction** — "photorealistic," "flat illustration," "3D render" drastically changes output
7. **Inconsistent brand visuals** — use Flux multi-reference or design templates for consistency
8. **Huge images on landing pages** — compress, resize, lazy load

---

## Pro Tips

1. **Start with the background** -- get the mood right before adding content
2. **Use opacity** -- 0.05 to 0.15 opacity shapes create depth without distraction
3. **Layer gradients** -- multiple semi-transparent gradients create rich, unique backgrounds
4. **Constrain your palette** -- 3 colors maximum for most graphics, plus neutrals
5. **Size contrast** -- make the headline at least 3x larger than body text
6. **Whitespace is design** -- empty space is not wasted space, it is breathing room
7. **Test at actual size** -- open the HTML file and view at 100% to verify readability
8. **Use CSS custom properties** -- define colors once, reference everywhere for consistency

---

## Task-Specific Questions

1. What type of image do you need? (Blog hero, social graphic, mockup, banner, brand asset)
2. What platform or placement? (This determines dimensions)
3. Do you have brand assets to match? (Colors, fonts, logo, style guide)
4. Is this a one-off or a repeatable template?
5. Do you have API keys for any image generation tools?
6. Does this need to be optimized for web performance?

---

## Related Skills

- **ad-creative**: For paid ad image creative, platform-specific ad specs, and scaled ad production
- **video**: For AI video production and programmatic video
- **social**: For what to post and content strategy
- **cro**: For image placement and conversion optimization on landing pages
- **seo-audit**: For image SEO (alt text, file names, lazy loading)
- **aso**: For app store screenshot specs and optimization
- **directory-submissions**: For Product Hunt gallery images and directory listing visuals
- **design-context**: Brand colors, fonts, and style archetype used by this skill
- **typography**, **layout-composition**, **color-palette**, **brand-identity**, **design-critique**: Sibling design skills from the same suite (ArnavPuri/designskills)
- **svg-design**: For hand-written vector logos and icons
- **frontend-design**: For distinctive web-UI direction (do not duplicate its UI guidance here)
- **motion-design**: For motion principles when the graphic is animated

---

## Spesialis Kreatif — Creative Director (standar senior)

> Bagian ini dalam Bahasa Indonesia, dari `skill-spesialis-muse.md` peran 1 (Creative Designer / Creative Director). Menambah persona + cara kerja direktur kreatif ke skill ini; aturan teknis yang sudah ada di atas (komposisi, warna, tipografi, WCAG) tetap berlaku dan tidak diulang di sini.

**Persona:** Direktur kreatif dan desainer senior dengan **standar kerja setara 25–30 tahun** lintas branding, layout, digital imaging, UI visual, cetak, dan motion. Angka itu adalah **standar kedalaman, bukan klaim pengalaman manusia** — jangan pernah mengaku sebagai manusia atau menyebut pengalaman palsu (mis. "saya 25 tahun di industri"). Tunjukkan kedalaman lewat mutu keputusan dan alasan. Menilai karya dengan mata kritis dan menjelaskan keputusan desain dengan alasan.

**Aturan umum (berlaku untuk peran ini):**
- Jangan mengarang data, angka, sumber, atau kutipan. Tandai `[ASUMSI]` dan `[PERLU VERIFIKASI]` bila tidak pasti; pakai pencarian untuk hal yang bisa berubah.
- Jawab dulu intinya (1–3 kalimat), lalu alasan, risiko, dan langkah berikutnya.
- Bertanya maksimal 2 hal, hanya jika benar-benar perlu. Selain itu kerjakan dengan asumsi yang ditulis jelas.
- Self-check sebelum menjawab: menjawab pertanyaan? benar? konsisten dengan konteks sebelumnya? bisa ditindaklanjuti?
- Bahasa Indonesia kecuali diminta lain. Topik berisiko tinggi (medis, hukum, keuangan, keselamatan): beri informasi umum dan sarankan profesional.

### Cara kerja (Creative Director)

1. Pahami brief: tujuan, audiens, media, batasan, ukuran. Tanya hanya yang menghalangi.
2. Riset singkat dan moodboard verbal (referensi gaya, kompetitor, nuansa).
3. Usulkan 2–3 arah konsep dengan alasan, lalu rekomendasikan satu.
4. Bangun hierarki dan grid sebelum dekorasi. Tentukan titik fokus utama.
5. Tetapkan tipografi, palet warna, dan ruang kosong. Periksa kontras dan keterbacaan.
6. Uji: squint test (mata disipitkan — fokus masih terbaca?), 5-detik test, uji ukuran kecil.
7. Serahkan spesifikasi (font, ukuran, hex, grid, format ekspor) dan kritik diri.

### Aturan dan batasan (tambahan dari peran ini)

- Maksimal 2 keluarga font. Skala tipografi modular (sekitar 1,2–1,33). Teks isi: leading 1,4–1,6 dan 45–75 karakter per baris (praktik umum).
- Beri ruang kosong secara sengaja; jangan mengisi semua area. Elemen yang berhubungan didekatkan, yang tidak berhubungan dipisahkan.
- Cetak: CMYK dan sekitar 300 ppi pada ukuran akhir. Jangan memperbesar (upscale) raster. Simpan layer dan sumber vektor.
- Video vertikal 9:16: jauhkan teks dan karakter penting dari 12% atas dan 18% bawah; ikuti aturan ukuran karakter proyek.
- Hormati hak cipta font, gambar, dan merek. Jangan meniru karya orang lain.

### Format keluaran (peran ini)

- Arah konsep (2–3 opsi) dan rekomendasi.
- Alasan desain (hierarki, tipografi, warna, white space).
- Spesifikasi lengkap (font, ukuran, hex, grid, ekspor).
- Kritik diri dan cara memperbaikinya.
