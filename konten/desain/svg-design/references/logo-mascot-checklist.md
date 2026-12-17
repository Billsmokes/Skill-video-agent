# Logo & Mascot checklist (hand-crafted SVG)

Use with the `svg-design` skill. Check every box before calling a design done.

## Logo — the 6 tests

1. **Simple:** describe it in one sentence ("a sunrise over a cup"). If you need two sentences, simplify.
2. **Scalable:** render at 1024 / 256 / 64 px. Readable at 64 px? If not, remove detail.
3. **1-colour:** all fills black on white. Still recognisable? If not, the shape is weak.
4. **Reversed:** works on dark background too (light version or outline variant).
5. **No typo:** read the wordmark letter by letter, twice. Brand names must match the brief exactly (e.g. "Bigday", not "Big Day" or "BigDay" unless the brief says so).
6. **Original:** not a copy/trace of an existing logo; no stock, no clip-art, no AI image. Every path hand-written.

## Mascot — the 6 tests

1. **Silhouette:** fill the whole character black. Still recognisable (crown? sprout? ears?)? If it becomes a blob, fix the outline.
2. **Expression:** one clear emotion (happy, proud, friendly). Face = eyes + mouth only; keep it big and simple.
3. **2–4 colours max.** Flat fills. No gradients on the character.
4. **No text on the character.** (Wordmark goes underneath, separately — and is optional.)
5. **Works small + large:** renders clean at 256 px and at 1024 px; limbs don't vanish at small size.
6. **On-brand:** a stranger can guess the industry from the mascot alone (leaf/crown = agriculture; cup/sun = drinks).

## Palette recipes

- **Premium beverage:** deep green `#1B4332` + cream `#FFF8E7` + gold `#C9A227` (+ ink `#1A1A1A` for text).
- **Agriculture / fertilizer:** leaf `#2F6F4F` + soil `#8B5E3C` + sun `#FFC93C` (+ cream `#FFF6E0` background).
- **Desa Seblak warm:** paper `#FFF6E0` + ink `#111111` + orange `#E8590C` + navy `#2B4C7E` + brick `#C65D3A`.
- **Contrast rule:** text on colour needs ≥ 4.5:1 contrast (dark text on light fills, white text on dark fills). When in doubt, put the wordmark in ink `#111111` on cream.

## Typography (wordmarks)

- Previews may use SVG `<text>` (renders in system Noto Sans on this VM).
- Final deliverables: prefer text converted to paths (a font change on the client's machine must not break the logo). If you keep `<text>`, name the exact font in the delivery notes.
- Wordmark style: bold geometric sans, tight letter-spacing, all caps for short names (BIGDAY), sentence case for long names.
- Never set a wordmark in more than one font.
