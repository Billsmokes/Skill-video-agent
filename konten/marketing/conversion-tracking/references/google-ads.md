# Google Ads

Form/booking setup (Part A), call-conversion summary, and diagnostics (Part B). The agent usually cannot log into the user's ad account, so account steps say exactly where to click and what to report back; website and GTM steps the agent may do directly. Full call setup and the A–H failure catalog are in the detail files at the end — open them when the task is phone calls or a specific failure.

## Part A: setup from zero

### Before you start

You need Ads account access (the user has it, you guide them), the form/booking tool in play, and an install-path decision: check page source for a `GTM-` container or ask. GTM installed → Path A; not → Path B. Never both — that double counts.

Detection recipes cover 22 tools plus 4 universal patterns (phone clicks, file downloads, thank-you pages, generic AJAX forms). Canonical dataLayer event names are in `../assets/gtm-recipes/event-map.json` and `../assets/snippets/README.md` (e.g. Gravity Forms pushes `gravity_form_submitted`). Supported: Acuity Scheduling, Cal.com, Calendly, Contact Form 7, Divi Forms, Elementor Forms, Fluent Forms, Formidable Forms, Forminator, Framer Forms, Gravity Forms, HubSpot Forms, Jotform, Ninja Forms, Squarespace Forms, Tally, Typeform, Webflow Forms, Wix Forms, Wix Bookings, WPForms, WS Form.

Duplicate pre-check before installing: fetch page source for an existing `AW-` ID, a `gtag('event', 'conversion'` call, or an Ads conversion tag inside GTM. If the same action is already tracked, fix or replace that setup — two tags for one form is the classic overcount.

How it fits: (1) detection code pushes a dataLayer event on real submission; (2) the Ads conversion tag hears it and reports with Conversion ID + Label; (3) Conversion Linker (Path A) or the Google tag (Path B) stores the gclid auto-tagging appends to ad URLs; (4) Google matches conversion to click and credits the campaign. Collect along the way: Conversion ID + Label (Step 2), whether auto-tagging is on (Step 9), and the action's Status reading whenever verification is in question.

**Acuity only (both paths):** also paste `../assets/snippets/acuity-scheduling-field.html` into Acuity's Custom Conversion Tracking field (Integrations → Custom Conversion Tracking) with the site's own address in `SITES`, or no booking reaches the page. That field also runs for package/gift-certificate purchases, so count only events where `acuity_type` is `appointment`.

### Path A, with Google Tag Manager (recommended)

End state: GTM does all listening/firing, nothing pasted into site code. User does Steps 1–2 in Ads and reports 2 values; agent can usually do 3–5 with GTM access, else guide.

**Step 1 — Create the conversion action.** User: Goals icon → Conversions → Summary → + Create conversion action (older: + New conversion action) → Website. If Google scans the site, skip "Automatically without code" and add manually. Category Submit lead form (Book appointment for Acuity, Cal.com, Calendly, Wix Bookings), clear name like "Lead form submitted", value off or one value per conversion, counting One, save. Expect status "Unverified" — normal now. No Goals menu = Smart Mode, switch to expert mode. URL-visit-only option = the automatic route (counts page loads, not submissions); go back and add manually.

**Step 2 — Grab Conversion ID and Label.** Click the action's name → "Tag setup" → "Use Google Tag Manager"; user reads back both. "Install the tag yourself" shows the same values after `AW-` and after the slash in `send_to`. Expect all-digit ID (123456789) and short mixed-case label (AbCdEfGhIj). No Tag setup section = URL-based/imported action with no label; recreate per Step 1. Strip any `AW-` prefix (the script also strips it).

**Step 3 — Build the import file.** One GTM file bundling detection tag + Ads conversion tag + Conversion Linker:

`python3 ../scripts/build_recipe.py --tool {tool} --send google-ads --conversion-id {id} --conversion-label {label} -o import-me.json`

Tool key from `../assets/gtm-recipes/event-map.json`. Stdlib only, runs from any folder (paths resolve relative to the script). Expect "wrote import-me.json" plus the event detected and destination. "invalid choice" = misspelled/unsupported tool key (26 keys in event-map.json); missing-flag complaint = Step 2 values not passed.

**Step 4 — Import into GTM.** Container → Admin → Import Container → import-me.json → Existing workspace (usually Default Workspace) → Merge → Rename conflicting tags, triggers, and variables → review preview → Confirm. Expect ~3 tags + 1 trigger added, no deletions. A renamed duplicate Conversion Linker: keep 1, delete the other. Deletions in preview = Overwrite was chosen; stop.

**Step 5 — Preview, test, publish.** GTM Preview → connect to the form page → submit a test (ask the user first on production). In Tag Assistant, the tool event (e.g. `gravity_form_submitted`) appears once in the timeline and "Google Ads Conversion" fired on it. Then Submit → Publish. No event = cross-domain iframe or wrong tool guess (recheck `../assets/snippets/README.md`); event twice = snippet installed twice (site head + GTM), remove one.

### Path B, no Google Tag Manager

End state: 3 pieces in `<head>` via the platform's custom-code setting — detection snippet, Google tag, conversion listener. No GTM account.

**Step 6 —** Steps 1–2 exactly; "Install the tag yourself" is natural here, both values in its code. Same failure modes.

**Step 7 — Install detection.** Paste `../assets/snippets/{tool}.js` inside a `<script>` tag in `<head>` (WordPress header scripts, Webflow/Framer custom code, etc.). After a test submission, `window.dataLayer.filter(e => e.event)` in console shows the tool event (e.g. `typeform_form_submitted`) exactly once. Nothing = snippet not on the form page or wrong tool; twice = installed twice.

**Step 8 — Google tag + listener.** Paste in `<head>` (detection also in place), replacing `AW-XXXXXXXXX` (AW- + ID), `YYYYYYYYYYY` (label), `TOOL_EVENT_NAME` (canonical event from event-map.json):

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>

<!-- Conversion listener. Fires when the detection event is pushed -->
<script>
  (function () {
    window.dataLayer = window.dataLayer || [];
    var originalPush = window.dataLayer.push;
    window.dataLayer.push = function (obj) {
      var result = originalPush.apply(this, arguments);
      if (obj && obj.event === 'TOOL_EVENT_NAME') {
        gtag('event', 'conversion', {
          'send_to': 'AW-XXXXXXXXX/YYYYYYYYYYY'
        });
      }
      return result;
    };
  })();
</script>
```

Expect a Network request to googleadservices.com or google.com containing `/pagead/conversion/` with ID + label. None = unreplaced placeholder (search source for XXXXXXXXX) or event-name mismatch; 400-style response often = wrong label.

### Step 9 — Auto-tagging check (both paths)

Without a gclid on every ad click, tagged conversions cannot be credited. User: Admin icon → Account settings → Auto-tagging → confirm "Tag the URL that people click through from my ad" is checked; if not, check + Save. Clicking their own ad should land on `?gclid=`. Box on but no gclid = redirects stripping parameters (Part B click-ID chain, `audit-playbook.md`).

### Enhanced conversions

This setup does not send the lead's email. Free next step is browser-side: enable enhanced conversions on the action and supply user-provided data in GTM (automatic detection, CSS selector, or dataLayer variable) or the Google tag; it rides the same blocker/cookie losses. Server-side paths (uploader, managed tool, own backend) are the alternative where blockers/iframes hide the email — see `server-side.md` if match quality matters.

### Verification (observable checks, in order)

1. **Tag Assistant** (tagassistant.google.com): connect, submit a test, confirm the Ads conversion tag fires on the detection event.
2. **Status column** (Goals → Conversions → Summary): "Unverified" is normal up to 48 hours, occasionally 72, then "Recording conversions". "No recent conversions" after that = tag healthy, just quiet.
3. **Troubleshoot link:** hovering a stuck "Unverified"/"Tag inactive" launches Tag Assistant against the site — use before assuming the worst.
4. **Real ad click test:** website conversions only count after an ad click; a bare test proves firing but never appears. Click a live ad, submit, check next day.
5. **3-day rule:** never judge a window ending <3 days ago; conversions post against click date and arrive late, so recent totals grow retroactively.
6. **Duplicate scan:** only 1 Primary action per real-world action. A GA4 key-event import for the same form also at Primary → demote one to Secondary or bidding counts every lead twice.
7. **Expectations:** even perfect browser-side setup misses typically 10–30% (audience-dependent) to ad blockers, Safari cookie limits, cross-device journeys. Environmental, not a bug — `discrepancies.md`.

## Call conversions (summary)

Phone-led businesses: choose by what bidding should optimize toward. `tel:` click (`phone-click.js`) = free intent signal, all countries, Secondary at most — not answered calls. **Calls from ads** (forwarding number on call/location assets) and **Website call conversions** (number swap after an ad click) = free answered-call paths, eligible countries only, Ads traffic only, minimum call length (default 60s); layer them, they cover different surfaces. Third-party tracker (CallRail, CallTrackingMetrics, Invoca, WhatConverts) = paid, cross-channel, recordings/DNI. Offline import = qualified/booked calls from CRM/call log (Data Manager API, needs gclid or normalized phone/email; Google's Calls via uploads matches caller + start time, needs forwarding numbers, no gclid, unavailable in Phone call lead category).

Rules that bite: never run two number-swap scripts on one displayed number; as soon as real call tracking is live, remove the `tel:` action or demote to Secondary; website swap needs auto-tagging on and the number as exact plain text. Full option table, pre-checks, both setup paths, `gtag` phone config, and the `#google-wcc-debug` Force test are in `google-ads-call-conversions.md`.

## Part B: diagnostic reference

Compiled August 2026 from Google Ads Help, practitioner blogs, and community threads (sources in the failure catalog). Fix assets: `../assets/snippets/`, `../assets/gtm-recipes/`, merged/ID-injected by `../scripts/build_recipe.py`.

### B.1 Diagnostic surfaces (check first, in order)

**1.1 Status column** (Goals → Conversions → Summary) — highest-value signal:

| Status | Meaning |
|---|---|
| Unverified | Tag never seen firing. Normal a few hours, up to 48h after setup; persisting for days = never installed, wrong ID/label, or fires where nobody visits |
| Recording conversions | Tag seen, conversions in last 7 days. Healthy |
| No recent conversions | Tag detected, zero conversions in 7 days. Tag works; low/no volume or snippet page unreachable. Not necessarily broken |
| Tag inactive / Inactive | Tag no longer seen and no conversions in 7 days; UI shows last-detected + last-conversion dates. Correlate with redesigns, GTM publishes, plugin updates |
| Needs attention | Active with errors (commonly enhanced-conversions data). Open Diagnostics |
| Misconfigured | Worked, now stopped entirely from setup error/broken tag. Most urgent; ≠ Unverified (never seen) |
| Awaiting conversions | No conversions in 7 days, expected if created <48h ago, campaigns paused, or traffic too low. Check campaigns run before diagnosing the tag |
| Removed | Deleted/disabled (re-enable) — or manually deleted/archived on purpose, possibly by a previous agency; ask before recreating |

Tag Diagnostics separately grades tags excellent / good / needs attention / urgent, and there are three enhanced-conversions reports (web tag, web API, leads) — ask which screen the user means before interpreting "diagnostics says there's a problem". The last-detected date dates the breakage: ask what changed on site/GTM/plugins that day.

**1.2 Troubleshoot:** hovering Unverified/Tag inactive/Needs attention shows **Troubleshoot**, launching Tag Assistant.
**1.3 Diagnostics** (Goals → Summary → Diagnostics): Excellent / Good / Needs attention / No recent data / Urgent, plus missing user_data, formatting, low-match alerts.
**1.4 Auto-tagging** (Admin → Account settings) must be ON for gclid attribution and offline/CRM import.
**1.5 Other surfaces:** "Maintain your Google tag" ("Website redirects are losing click data" warning); action settings (Count One/Every, click window default 30d, attribution, Primary/Secondary); Segment → Conversions → Conversion action on campaign tables (which action made the numbers — catches double counting); "by conv. time" columns (default reporting is click date).

### B.2 Tag anatomy

Google tag: `gtag/js?id=AW-XXXXXXXXXX` script + `gtag('config', 'AW-XXXXXXXXXX')` (full snippet in Step 8). IDs: `AW-` Ads, `G-` GA4, `GTM-` container, `DC-` Floodlight. A page with only `G-`/`GTM-` can still work if Ads conversions run through GTM — check container contents before declaring missing. Event snippet: `gtag('event', 'conversion', {'send_to': 'AW-ID/LABEL', 'value': 0.0, 'currency': 'USD'})`; Google offers page-load (thank-you) or click (`gtag_report_conversion(url)`) variants. GTM pattern: container snippet in head + noscript iframe; inside, Ads Conversion Tracking tag (ID + Label) + Conversion Linker on All Pages.

Network proof: classic `googleadservices.com/pagead/conversion/{ID}/?...label={LABEL}`; consent-aware `google.com/pagead/1p-conversion/...` and `.../ccm/collect`. `gcs` encodes consent (`G111` granted, `G100` denied), `gcd` = Consent Mode v2 state; `gcs=G100` = modeled at best, not recorded.

**gclid lifecycle:** (1) auto-tagging appends `?gclid=` (iOS/privacy: `gbraid`/`wbraid`); (2) it must survive every redirect to the tagged page; (3) Google tag/Linker stores it in first-party cookies `_gcl_aw` (gclid), `_gcl_gb` (wbraid/gbraid), `_gcl_dc` (dclid) — Linker on ALL pages, before conversion tags; (4) event snippet sends it with the ping; (5) Google keeps gclid 90 days (older offline imports fail) and the conversion must land inside the click window (default 30d). Chain test: visit `landingpage?gclid=TEST123` → survives redirects → `_gcl_aw` contains TEST123 → submit → conversion ping in Network.

### B.3 Failure catalog (index)

Full symptoms/fixes in `google-ads-failure-catalog.md`: **A** tag missing/never firing (A1–A6) · **B** fires but conversion moment missed — form triggers, iframes, thank-you mismatch, overcounting (B1–B6) · **C** click-ID chain broken — auto-tagging, gclid stripping, Linker, cross-domain (C1–C6) · **D** consent & privacy (D1–D3) · **E** account config — Secondary, windows/lag, Count, goal exclusions (E1–E4) · **F** GA4 imports & mismatch (F1–F2) · **G** offline/CRM & enhanced conversions (G1–G5) · **H** phone-call conversions (H1–H7).

### B.4 Ranked prevalence

1. Tag/trigger never fires for the real form flow (B1/B2/B4)
2. Tag removed or GTM unpublished after site changes (A2/A3)
3. Secondary vs Primary / column misreading (E1)
4. Consent Mode misconfiguration post-CMP (D1)
5. gclid chain broken (C1–C3)
6. Wrong ID/label or wrong account (A4/A5)
7. GA4-import confusion and mismatch panic (F1/F2)
8. Timing misreads (E2)
9. Duplicate counting (B6)
10. Offline/EC import failures (G1–G4) — lower volume, highest per-case complexity

### B.5 Suggested audit order

1. Account surface: statuses + last-detected dates; Primary/Secondary; counts; windows; auto-tagging; campaign goals; Diagnostics; segment by action.
2. Date correlation: flatline date vs deploys/GTM versions/CMP installs.
3. Page source: AW-/GTM- on landing + thank-you; duplicates; consent defaults.
4. Live walk: `?gclid=TEST` → redirect survival → `_gcl_aw` → submit → conversion ping + gcs; Tag Assistant.
5. Attribution back-end: GA4 link/import; CRM gclid capture; upload errors; EC diagnostics.
6. Only then conclude "tracking is fine, the campaign just isn't converting".

## Detail Files

- `google-ads-call-conversions.md` — full phone-call setup: 5-option comparison, `phone-click.js` rules, pre-checks, Calls from ads, Website call conversions (GTM + gtag), `#google-wcc-debug` verification. Open with `muse.read` for any call-tracking setup or choice between `tel:` clicks and answered-call tracking.
- `google-ads-failure-catalog.md` — Part B.3 categories A–H with prevalence, symptoms, and fixes, plus key sources. Open with `muse.read` when diagnosing a specific failure (stuck Unverified, Tag inactive, double counting, consent, gclid stripping, GA4 mismatch, offline/EC errors, phone swap failures).
