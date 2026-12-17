# Consuming a beat map in Remotion

`scripts/beatmap.py` writes `{ tempo, beats, onsets, duration }` in seconds.
Load the JSON as a static asset (import it, or `staticFile` + `fetch` in
`getInputProps` — simplest is a plain `import beatmap from "./beatmap.json"`).

## Helpers (plain JS, no dependency)

```ts
// Nearest beat at or before time t (seconds)
function beatIndexAt(beats: number[], t: number): number {
  let lo = 0, hi = beats.length - 1, ans = -1;
  while (lo <= hi) {
    const mid = (lo + hi) >> 1;
    if (beats[mid] <= t) { ans = mid; lo = mid + 1; } else hi = mid - 1;
  }
  return ans;
}
// Progress (0..1) through the current beat — drives a pulse.
function beatProgress(beats: number[], t: number): number {
  const i = beatIndexAt(beats, t);
  if (i < 0 || i + 1 >= beats.length) return 0;
  return (t - beats[i]) / (beats[i + 1] - beats[i]);
}
// Time of the next onset at or after t (for scheduling a pop).
function nextOnset(onsets: number[], t: number): number | null {
  const i = onsets.findIndex((o) => o >= t);
  return i === -1 ? null : onsets[i];
}
```

## Recipes

- **Camera pulse on the downbeat:** `scale = 1 + 0.03 * (1 - beatProgress)` —
  a 3% push that relaxes across each beat. Subtle; more reads as a glitch.
- **Cut on the beat:** pick scene boundaries from `beats` (every 4th or 8th
  beat for a 60s Short). Never cut mid-word — cross-check against the
  faster-whisper word timings and nudge to the nearest word gap.
- **Walk cycle in time:** step duration = `60 / tempo` seconds per step
  (one step per beat) or half that for a double-time walk.
- **Text pop on onsets:** trigger a scale pop when `nextOnset` falls inside
  the current frame's time window.
- **First second:** the beat grid is unreliable before ~1s (tracker lock-on).
  Use onsets, or hold a static frame, until the first solid beat.

## Pre-render checklist

- [ ] `tempo` sane for the genre (tech-house ~120–128, dangdut ~110–130)?
  If it reads exactly half/double, re-run with `--start-bpm`.
- [ ] Beat spacing steady? Print the first 10 diffs — wild jumps mean the
  tracker lost the pulse; fall back to onsets.
- [ ] Beat map generated from the **final mix bed**, not a temp track —
  re-rendering the bed invalidates the map.
