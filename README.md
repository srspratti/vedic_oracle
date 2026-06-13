# Jyotish Oracle — Production MVP

Vedic astrology workbench: full natal chart, all 16 divisional charts (Shodashavarga), Vimshottari Maha/Antar/Pratyantar dashas, live gochara (transits), Desha-Kala Prashna (horary), and an AI judgment engine that cites BPHS, Phaladeepika, Saravali, Jataka Parijata, Prashna Marga, Shatpanchasika and Brihat Samhita at text-and-chapter level.

## Architecture

```
site/
  index.html      Entire app: UI + self-contained sidereal ephemeris (no dependencies, no build step)
  api/oracle.js   Serverless proxy to the Anthropic API (keeps your key server-side)
  package.json
```

- **All chart math runs in the browser.** Birth data never leaves the device.
- **Only AI questions** (question text + a numeric chart summary) hit `/api/oracle`.
- Ephemeris: compact analytic theory (Schlyter elements + major lunar/Jupiter/Saturn perturbations), Lahiri ayanamsa, mean Rahu. Accuracy ≈ 1–3 arc-minutes — validated against a reference chart (lagna within 0.5°, all rasi/nakshatra/pada placements exact). For commercial D-60 readings, see the Swiss Ephemeris upgrade in the roadmap.

## Deploy in 5 minutes (Vercel)

```bash
npm i -g vercel
cd site
vercel                      # first deploy
vercel env add ANTHROPIC_API_KEY   # paste your key from console.anthropic.com
vercel --prod
```

Netlify alternative: move `api/oracle.js` to `netlify/functions/oracle.js`, adapt to the handler signature, add a redirect from `/api/oracle`.

No API key configured → charts, vargas, dashas and transits all still work; only Prashna/Ask show a graceful error.

## Pre-launch checklist

- [ ] Custom domain (e.g. `jyotishoracle.com`) + HTTPS (automatic on Vercel)
- [ ] OG image (1200×630) — screenshot of the varga grid works beautifully
- [ ] Plausible or Fathom analytics (one `<script>` tag; both are cookieless)
- [ ] Rate-limit `/api/oracle` (Vercel WAF rule or `@upstash/ratelimit`) before any paid traffic
- [ ] Terms page: guidance-not-advice disclaimer is already in the footer; expand for paid tiers
- [ ] Test the three timezone edge cases: negative UTC offsets, half-hour offsets (IST 5.5), date-line births

## Go-to-market (suggested)

1. **Content engine first:** publish weekly chart breakdowns on the Substack ("Graha Darshan" positioning — *Vedic astrology for the thinking practitioner*) with screenshots from the app; every post links to the free workbench.
2. **Free tier:** charts, vargas, dashas, transits — unlimited, no signup. This is the shareable hook.
3. **Paid tier ($/question or subscription):** Prashna judgments and Ask-the-Oracle, since those carry API cost. Gate with a lightweight key/Stripe paywall on `/api/oracle`.
4. **Credibility wedge:** the citation policy (chapter-level references, no invented verses, stated uncertainty) is the differentiator against every other AI astrology product. Lead marketing with it.

## Roadmap

- Swiss Ephemeris (WASM) for arc-second precision and true node — drop-in replacement for `tropicalPositions()`
- Ashtakavarga overlays + gochara vedha
- Shadbala, vargottama and combustion flags
- Saved profiles (add auth before storing birth data server-side — it is sensitive personal data under GDPR/Law 25 in Québec)
- Muhurta finder; KP sub-lord table; Jaimini karakas and arudhas
- PDF report export

## Accuracy disclaimer (keep visible in product)

The built-in ephemeris is accurate to a few arc-minutes. Placements within ~0.1° of a sign or varga boundary (especially D-60) should be verified against Swiss Ephemeris / Jagannatha Hora before publication or paid delivery.

## v1.1 — Worldwide location + desha-anchored Prashna

- **Location search (birth & Prashna):** type any city; resolves to coordinates via OpenStreetMap Nominatim (free, no key) and estimates the UTC offset from longitude (user confirms). `⌖ Here` uses browser geolocation.
- **Desha source for Prashna:** choose *my location now* (pure horary), *querent's birthplace* (anchored to the cast chart — folds in natal promise + running dasha), or *another place*. The pane explains why deśa–kāla–pātra changes the rising sign and therefore the verdict.

### Geocoder note for production
Nominatim's policy caps usage at ~1 req/sec and requires a descriptive User-Agent / Referer. The app debounces to 450 ms, which is fine for interactive use. Before any real traffic volume, either:
1. self-host Nominatim, or
2. swap `geocode()` for a keyed provider (Google Places, Mapbox, LocationIQ) — the function returns `[{name,lat,lon}]`, so only its body changes.

For accurate historical timezones (DST, war-time offsets), add a tz database lookup (e.g. `tz-lookup` + `luxon`) inside `tzOffsetHours()`; the current longitude estimate is within ~1 hour and the field stays user-editable.

`nominatim.openstreetmap.org` must be reachable from the browser — no server change needed.

## v1.2 — Sign-label toggle

A toggle bar under the tabs switches every chart (Janma, all 16 vargas, Gochara, Prashna) between three sign-label styles:
- **Symbols** — the zodiac glyphs ♈–♓ (default; cleanest for dense varga grids)
- **Names** — three-letter sign names (Ari, Tau … Pis)
- **Numbers** — 1–12 by **sign**, not house position (Aries=1 … Pisces=12), the standard North-Indian convention so a number always means the same rashi regardless of which house it falls in

Switching is instant and re-renders only the chart graphics — no recomputation and no new API calls for an already-cast Prashna.

## v1.3 — Four new modules

- **Patterns (Dasha-Darpana):** the user flags charged life-areas (chips) and describes patterns in their own words; the Oracle maps each to the exact placements, lordships, running dasha and transits driving it, explains the astrology, then gives classical, agency-affirming suggestions. Includes a professional-help note when a pattern touches health/finance/legal/mental-health.
- **Learn (Path of the Graha):** a Duolingo-style track — 6 lessons (Rashis → Grahas → Bhavas → Nakshatras → Dasha → Vargas), instant feedback with explanations, XP, streak, and a locked/current/done node path. Progress is in-memory for this MVP (see note below).
- **Basics & Library:** four expandable primers plus a curated reading list from beginner to classical, linking public-domain texts on archive.org. No copyrighted text is reproduced.
- **Astrologers:** filterable directory (tradition/language/session type) with a booking-request flow that posts to `/api/booking`.

### Progress persistence
Learn-module XP/streak is in-memory (resets on reload) because browser storage isn't used in this build. To persist: add the user-accounts step from the roadmap and store progress server-side, or (if self-hosting outside an embedded sandbox) swap `PROG` for `localStorage`.

### Wiring the booking endpoint
`/api/booking` logs every request and, if `RESEND_API_KEY` + `BOOKING_TO` env vars are set, emails it to you. Replace the astrologer list (`ASTROLOGERS` array in index.html) with your real roster, and point bookings at your scheduler (Cal.com, Calendly) or a payments flow when you add paid sessions.

---

# HOSTING & DOMAIN — go live in under an hour

## 1. Get the code into a repo
```bash
cd jyotish-oracle
git init && git add . && git commit -m "Jyotish Oracle MVP"
# create an empty repo on github.com, then:
git remote add origin https://github.com/<you>/jyotish-oracle.git
git push -u origin main
```

## 2. Deploy (Vercel — recommended, free tier is enough to launch)
1. Go to vercel.com → **Add New → Project** → import your GitHub repo.
2. Framework preset: **Other**. Root directory: the folder containing `index.html` and `api/`.
3. Add Environment Variables:
   - `ANTHROPIC_API_KEY` — from console.anthropic.com (powers Ask, Prashna, Patterns)
   - `RESEND_API_KEY` and `BOOKING_TO` — optional, for astrologer booking emails
4. **Deploy.** You get a live URL like `jyotish-oracle.vercel.app` immediately.

`api/oracle.js` and `api/booking.js` are picked up automatically as serverless functions at `/api/oracle` and `/api/booking`.

**Netlify alternative:** drag-and-drop the folder at app.netlify.com/drop for a static preview; for the functions, move `api/*.js` to `netlify/functions/`, adapt the handler signature, and set the same env vars under Site settings → Environment.

## 3. Buy and connect a domain
1. Register a name at Namecheap, Cloudflare Registrar (cheapest, at-cost), Porkbun, or Google/Squarespace Domains. Good candidates: `jyotishoracle.com`, `grahadarshan.com`.
2. In Vercel: **Project → Settings → Domains → Add** your domain.
3. Vercel shows the DNS records to set. At your registrar, either:
   - point the domain's **nameservers** to Vercel (simplest), or
   - add the **A record** (`76.76.21.21`) for the apex and a **CNAME** (`cname.vercel-dns.com`) for `www`.
4. Wait for DNS propagation (minutes to a few hours). **HTTPS is issued automatically** — no certificate work.

## 4. Pre-launch hardening (do before paid traffic)
- **Rate-limit** `/api/oracle` and `/api/booking` (Vercel WAF, or `@upstash/ratelimit` with Upstash Redis free tier) so your Anthropic bill can't be run up by abuse.
- **Privacy/Law 25 (Québec) + GDPR:** birth data is sensitive. It stays client-side here; the moment you add accounts, publish a privacy policy and store it encrypted with consent. The booking flow shares a chart *summary* + email only on explicit user action — keep it that way.
- **Analytics:** Plausible or Fathom (one script tag, cookieless, no banner needed).
- **OG image** (1200×630) — a screenshot of the varga grid is striking.
- **Geocoder:** Nominatim's free tier is rate-limited; for volume, switch `geocode()` to a keyed provider (LocationIQ/Mapbox).

## 5. Custom email (looks professional)
Add an email host (Google Workspace, Zoho Mail free, or your registrar's forwarding) so `hello@yourdomain.com` works, and set the Resend `from:` address to your domain after verifying it in Resend.

## Cost to launch
Vercel Hobby: **$0**. Domain: **~$10–15/yr**. Anthropic API: pay-per-use (a typical reading is fractions of a cent to a few cents). Resend: free up to 3k emails/mo. You can be live today for the price of a domain.
