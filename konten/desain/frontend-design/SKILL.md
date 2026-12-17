---
name: frontend-design
description: "Desain frontend yang khas dan disengaja — arah estetika, tipografi, dan pilihan visual yang tidak terasa seperti template — plus pola UI / 21st.dev pattern library (12.000+ komponen React/Tailwind dari 21st.dev) yang diterjemahkan ke plain HTML/CSS/JS: scroll-expand hero, liquid glass button, aurora background, bento grid, marquee, image accordion, dan sidebar. Use when building or reshaping a UI, for 'desain frontend', '21st.dev pattern', '21st.dev patterns', 'bento grid', 'aurora background', or 'liquid glass'."
license: Complete terms in LICENSE.txt
---

# Frontend Design

Approach this as the design lead at a design studio known for giving every client a distinct visual identity that is not mistaken for anyone else's. This client has already rejected proposals that felt cliché or templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take aesthetic risk if justified.

## Ground your designs in the subject matter

If the brief does not identify what the product or subject matter is, identify it yourself before designing, and confirm with the client. You can come up with one concrete subject, the design's audience, and the design's primary job, as a proposal. If there's any information in your memory about the client's preferences or context about what they're building, use that as a hint. The subject's industry, subject matter, materials, and vernacular are where distinctive visual choices come from — a design for a toy for girls aged 8–11 will be very aesthetically different from a dashboard for financial analysts. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is the first thing viewers will see. Open with the most characteristic thing in the subject's world, in the form that is most appropriate: a headline, an image, an animation, a live demo, an interactive moment, or other treatments. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the default treatment, so only use it if that's truly the best option.

Typography carries the personality of the page. You don't need a different typeface for display or headline text and body content: use one family or two, and if two, make them clearly distinct.

Choose your typefaces deliberately, not the default families you would reach for on any other project, and set a clear type scale following the default guidance of The Elements of Typographic Style with intentional weights, widths, and spacing. When type is used as a headline or visual element, use the type treatment itself as an active part of the design, not a neutral delivery vehicle for the content.

Default to line lengths of less than 80 characters. Serif typefaces can have slightly longer line lengths; give serif body text slightly more line-height than a sans-serif.

Avoid these default typographic treatments; they are the commonest tells of a generated page:
- Accenting just a single word or phrase in a headline, like putting one word in italic/bold or a different color.
- Using all caps for labels.
- Adding unnecessary typographic labels above content.

Visual structure is information. Structural devices like outlines, borders, numbering, eyebrows, dividers, labels, etc., encode useful information about the content rather than decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence — like a stepped process or a timeline. Before adding numbered markers, check the content really is a sequence.

Use non-user-triggered motion sparingly and deliberately, only to draw attention. A single orchestrated moment — one page-load sequence or one reveal — lands better than scattered effects; fade-and-slide-up entrances on each section and hover transitions on every card are the generic default and read as AI-generated. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy and placeholder content. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: plan, review against the brief, build, critique

For calibration, AI-generated design right now clusters around some traits:
1. a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent (often near #D97757 — Anthropic's own Claude-interaction accent, so on a user's brief it reads as a tell);
2. a near-black background with a single bright acid-green or vermilion accent;
3. a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns;
4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;
5. template chrome that appears whatever the subject: a tracked-out ALL-CAPS eyebrow label above every heading; meta strings joined with middle dots ('A · B · C'); labels built as 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

All traits are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, don't spend that freedom on one of these defaults. As with a hired human designer, there's often a careful balance between doing what you're good at and taking each project as a chance to experiment and learn.

Work in two passes. First, brainstorm a short design plan based on the client's design brief: create a compact token system with color, type, layout, and principles.
- Color: describe the core base palette as 4–6 named hex values.
- Type: the typefaces and their roles.
- Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Include alignment guidance; should the content be left aligned, center aligned, justified?
- Principles: the high-level guidance for what makes this page unique.

Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why. Only after you've confirmed the relative uniqueness of your design plan should you start to write the code, following the revised plan.

When writing the code, be careful of structuring your CSS selector specificities. It's easy to generate CSS classes that cancel each other out (especially with a type-based selector like .section and an element-based selector like .cta). This can happen often with padding/margin between sections.

## Restraint and self-critique

Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes. Critique your own work as you build, taking screenshots to review if your environment supports it — a picture is worth 1000 tokens. Consider Chanel's advice: before leaving the house, take a look in the mirror and remove one accessory. Human creatives have memory and always try to do something new, so if you have a space to quickly jot down notes about what you've tried, it can help you in future passes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand and use. They are design content, not decoration. Bring the same intentionality and minimalism to copywriting that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's perspective. Name things by what users will understand in simple language, not by how the system is built. A user manages notifications, not webhook config. Describe what something is or does in plain terms rather than selling it. Being specific and legible to new users is always better than being clever.

Use active voice as default. A CTA says exactly what happens when it is used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the tone conversational: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each written element do exactly one job.

## 21st.dev pattern library — pola UI siap pakai (plain HTML/CSS/JS)

Study notes from a read-only exploration of 21st.dev on 18 Nov 2026 (no account, no signup, no download). The library is 12,000+ React/TypeScript + Tailwind components in shadcn registry format. Our stack is plain HTML/CSS/JS (Spaces), so nothing below is copied code — it is patterns translated to vanilla CSS/JS. Source: 21st.dev. Use these patterns as a toolkit inside the design process above, never as a template that overrides the brief: the brief's own words always win, and a pattern is only used when it serves this specific subject.

### Components studied (7)

- Scroll media expansion hero — @arunachalam, 11.2K saves, MIT, source ui.aceternity.com. A small rounded media card below a huge title expands to full width on scroll, revealing a background image. Deps: next, framer-motion.
- Liquid Glass Button — Ali Imam @designali-in, 7K saves, NO license row shown (do not assume MIT). Glossy translucent buttons, backdrop blur, coloured glow behind the active one. Deps: @radix-ui/react-slot, class-variance-authority.
- Aurora Background — Manu Arora @manuarora700, 4.6K saves, MIT, source ui.aceternity.com. Dark background, large soft diagonal colour beams, heavily blurred. Dep: framer-motion only.
- Interactive Image Accordion — Le Thanh @minhxthanh, 4.4K saves, NO license row shown (do not assume MIT). Five vertical image strips; the hovered strip expands wide with photo + caption.
- Sidebar — Manu Arora @manuarora700, 3.8K saves, MIT, source ui.aceternity.com. Collapsed icon rail expanding on hover to reveal labels. Dep: framer-motion only.
- Bento Grid — Kokonut UI @kokonutd, 2.2K saves, MIT, source kokonutui.com. 2x2 dark cards: icon, status pill, bold title + metric, one-line description, hashtag pills, Explore link. Dep: lucide-react only.
- Testimonials with Marquee — Serafim @serafimcloud, 2.4K saves, MIT. Two rows of testimonial cards scrolling in opposite directions, edge fade masks, pause on hover. No deps listed.

### Repeated patterns (10)

1. Dark-first: `bg-black` / `bg-[#1c1c1c]` / `bg-neutral-950`, white headings, `text-neutral-400` / `text-zinc-400` secondary text.
2. Large radii and pills: `rounded-full` for buttons/badges, `rounded-3xl` for cards/media.
3. Gradient + heavy blur for depth: blurred diagonal beams (`blur(100px)`), glow behind active elements; layers `position: absolute; inset: 0; overflow: hidden; pointer-events: none` behind content.
4. Hairline borders + soft shadow: `border: 1px solid rgba(255,255,255,.1)`, cards `background: rgba(23,23,23,.5)` rather than solid panels.
5. Entrances: fade-up `opacity 0→1, y 40→0, delay 0.3s, duration 0.8s, easeInOut`; scroll-linked progress for expanding heroes.
6. Hover scale / smooth transitions: `hover: scale(1.05)`, `transition: all .5s–.7s ease`, `pauseOnHover` on marquees.
7. Big, tight typography: headings `3xl–7xl bold tracking-tight center`, body `sm–lg zinc-400`, labels `uppercase tracking-widest text-xs`.
8. Spacing system: `max-width: 1280px; margin: auto; padding: 16–32px`, sections `padding: 64–96px 0`, grids `gap: 16–24px`.
9. shadcn/ui conventions: `cn()` class merging, `cva` variants, Radix `Slot`/`asChild`, TypeScript props, data arrays mapped to components.
10. Data-driven composition: components take a small props object or an array (`items`, `link={label, href, icon}`) — swap content without touching animation code.

### Plain HTML/CSS/JS adaptations (5 + 1)

1. Marquee — pure CSS. Duplicate the row, `@keyframes marquee { to { transform: translateX(-50%); } }`, `animation: marquee 40s linear infinite`, `overflow: hidden`, edge fade `mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent)`, `animation-play-state: paused` on hover. No JS.
2. Bento Grid — pure CSS Grid (`repeat(2, 1fr)`, 1 column on mobile), `border: 1px solid rgba(255,255,255,.1)`, `border-radius: 24px`, `background: rgba(23,23,23,.5)`, hover `translateY(-2px)` + shadow, `transition: all .3s ease`.
3. Aurora background — 2–3 absolutely positioned divs with linear/radial gradients, `filter: blur(100px)`, `opacity: .6`, `pointer-events: none`, behind content; slow `@keyframes` drift for motion. No JS, no canvas.
4. Liquid Glass button — pure CSS: `background: rgba(255,255,255,.12)`, `backdrop-filter: blur(12px) saturate(160%)`, `border: 1px solid rgba(255,255,255,.25)`, `border-radius: 999px`, `box-shadow: inset 0 1px 0 rgba(255,255,255,.4), 0 8px 24px rgba(0,0,0,.3)`, hover `scale(1.05)`. Colour variants are just different background tints.
5. Scroll-expand hero — vanilla JS + CSS. `IntersectionObserver` or scroll listener computing progress, toggling a class that transitions the media container from `width: 320px; border-radius: 24px` to `width: 100%` with `transition: width .6s cubic-bezier(.22,1,.36,1)`; background opacity fades in at full expansion.
6. Image accordion (bonus) — flex children `flex: 1` → `flex: 4` on hover, `transition: flex .7s ease`, caption fades in on the active panel.

### When to use these patterns

- Use these patterns for new Spaces, landing pages, portfolios and dashboards. Dark-first + hairline borders + big tight type is the house look for such pages.
- Do NOT force the dark look onto pages whose style is already locked (e.g. PostFlow's Rip N Dip light streetwear style) — the patterns adapt, the palette follows the page.
- Reconcile with the principles above: the dark-first look and the fade-up entrances in this library overlap with the generic AI defaults listed in "Process" (near-black background, fade-and-slide-up on every section). Treat them as a starting vocabulary, not a finished design — pick at most one pattern as the memorable element, keep the rest quiet, and revise any part that reads like the default for any similar page.
- Demo of the adaptations: Space `pola-21st-dev-demo` (built 18 Nov 2026).

### Licence rules (21st.dev)

- MIT is shown explicitly on 5 of the 7 pages studied. Liquid Glass Button and Interactive Image Accordion showed NO licence row — do not assume MIT for those two.
- Several components are republished from other libraries (Aceternity UI, Kokonut UI) — check the original library's terms before reuse.
- Free tier without an account: browse, search and live previews are free; full component source, "Copy the code" and "Download source" need a free account (2 prompts/installs per day). The 21st MCP needs an account + API key; free = search unlimited, 2 retrievals/day. Account creation from the cloud browser is blocked by Cloudflare (Nov 2026) — the user creates it on his phone if ever wanted.
- Nothing in this section is copied code from 21st.dev — the adaptations above are original plain HTML/CSS/JS translations of observed patterns. Keep it that way: reimplement, do not paste component source.
