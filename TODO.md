# TODO — axy.one (triaged 2026-07-23)

Source: full design review of the deployed site (2026-07-21; 28 screenshots at
`~/.claude/jobs/c3007bdc/tmp/review/` + HTML/SEO/a11y audit) + session housekeeping.
Working file — not for committing.

**Legend**
- **Priority** (impact-ordered): `P0` unblockers → `P1` highest visitor impact → `P2` high
  impact-per-effort → `P3` polish → `P4` discretionary.
- **Mode**: `AUTO` — fully autonomous, no input needed · `INPUT` — needs Akshay (facts, copy,
  account, or a decision) · `VERIFY` — research/verification first, then act.
- **Effort**: `XS` <15 min · `S` <1 h · `M` a few hours · `L` multi-session.

**Suggested execution order**: A (2 min) → C+D+E as one autonomous bug-fix PR (everything
is mechanical) → B in parallel whenever Akshay supplies input → F once the tool decision +
account exist → G/H as discussed.

---

## A. Housekeeping — P0 · AUTO · XS

Unblockers from the last session, not review findings.

- [ ] `P0 · AUTO · XS` — Merge PR #32 (release-please) to cut v1.0.1.
- [ ] `P0 · AUTO · XS` — Delete stale remote branch `feature/output-checks` (PR #31 merged).
- [ ] `P3 · AUTO · S` — Update `CONTRIBUTING.md`.
- [ ] `P3 · AUTO · S` — Update `CODE_OF_CONDUCT.md`.

## B. Content & copy — P1 (the site undersells itself; nothing else compensates)

Highest impact bucket, but almost everything here is blocked on input from Akshay.

- [ ] `P1 · INPUT · M` — **Rewrite the home intro** (design-feedback item #4, still open).
      h1 is a full 86-char sentence; body is a 60-word semicolon chain of nine abstractions —
      not memorable. **Needs from Akshay:** what you do (one concrete line), 1–2 memorable
      specifics, current focus, the one takeaway. A short h1 also fixes the hero typography
      stack (bucket G). `index.markdown`
- [ ] `P1 · INPUT · L` — **Publish at least one real post** and unfeature "Welcome to
      Jekyll!" — the stock starter post is the only post, the sole Home featured card, and
      the sole feed entry. (Writing = Akshay; the unfeature/removal step itself is AUTO·XS.)
- [ ] `P1 · INPUT · S` — **Fix the Work dead end** — nav link #2 → "Nothing here yet."
      **Decision needed:** (a) hide the nav item until `site.work.size > 0` (data-driven in
      `_data/nav.yml` / sidebar), or (b) give the empty state the 404 treatment (big Radon
      heading, one line, link to Contact). Implementation of either is AUTO. Related: if
      hidden, decide whether `/work/feed.xml` (valid, zero entries) hides with it (bucket H).
- [ ] `P1 · INPUT · XS` — **De-duplicate the intro paragraph** — "I like getting to know
      people…" appears verbatim on Home and Contact (one with `-`, one with `–`). Which page
      keeps it depends on the intro rewrite above. `index.markdown`, `contact.md`
- [ ] `P1 · AUTO · XS` — Intro grammar (moot if the rewrite lands; real until then):
      "at a basic level in few languages" → "in a few languages"; "and most importantly
      keen" → "and most importantly I'm keen"; `-` vs `–` inconsistency.

## C. Accessibility bugs — P2 · AUTO (mechanical, part of one small PR)

- [ ] `P2 · AUTO · S` — **Theme toggle has no keyboard focus indicator.**
      `_tailwind/app.css:119` uses `.app-theme-toggle:focus-within`, but the checkbox is a
      *sibling* of the label (`_includes/app-chrome.html:19` vs `:44`) so it never matches.
      Fix: `#theme-toggle:focus-visible ~ .app-theme-toggle { outline: 2px solid
      var(--color-focus); outline-offset: 2px; }` (nav toggle at `app.css:291` is the
      correct pattern). Verified visually; Lighthouse won't catch it.
- [ ] `P2 · AUTO · S` — **Static theme-toggle `aria-label`** ("Switch to light theme")
      never updates — wrong announcement when already in light mode. Sync it in the toggle
      JS (`app-chrome.html`), and consider `role="switch"` semantics.
- [ ] `P2 · AUTO · S` — **Footer is inside `<main>`** so it's not a `contentinfo`
      landmark — move outside `<main>` in `_layouts/default.html`. Also the `aria-hidden`
      ❤️/🚬 leave screen readers hearing "Jekyll + Tailwind + + · set in Monaspace" —
      restructure so hidden emoji don't strand the joiners. `_includes/footer.html`
- [ ] `P2 · VERIFY · XS` — **Nav-toggle focus outline** — the badge darkening proved
      `:focus-visible` matches, but the 2px avatar outline itself was never visually
      confirmed (zoom attempt failed). Check in a real browser alongside the theme-toggle
      fix. `app.css:291`

## D. SEO & metadata bugs — P2/P3 · AUTO (same mechanical PR)

- [ ] `P2 · AUTO · XS` — **`twitter:creator` malformed on every page:** emits
      `@Akshay Bhalotia` (display name, contains a space). Set
      `author.twitter: akshay_bhalotia` in `_config.yml` so jekyll-seo-tag emits the
      handle. (`twitter:site` is already correct.)
- [ ] `P2 · AUTO · XS` — **`/posts/` and `/work/` ship the home fallback meta description**
      ("Home page for Akshay Bhalotia…") — duplicate + wrong on 3+ URLs (incl. generated
      category/date pages). Add `description:` front matter to `posts/index.html`,
      `work/index.html`.
- [ ] `P2 · AUTO · XS` — **404 page metadata:** tab title is just "Akshay Bhalotia"; emits
      `canonical → /404.html`. Add a title ("Page not found") + `noindex`. `404.html`
- [ ] `P2 · AUTO · S` — **Category chips 301-hop:** chips link `/posts/jekyll` → 301 →
      `/posts/jekyll/`; sitemap/canonical use the slashed form. Emit trailing slash in
      `_includes/category-chip.html` / `category-list.html`. (Related inconsistency: post
      permalinks are slash-less, archive pages slashed.)
- [ ] `P3 · AUTO · XS` — Date archive (`/posts/2020-01-18/`) is thin near-duplicate content
      in the sitemap — `sitemap: false` on generated date pages.
      `_plugins/archive_generator.rb`
- [ ] `P3 · AUTO · XS` — Card-title semantics: posts index cards use `<h2>`, home featured
      cards use `<p class="font-bold">` — align. `_includes/featured-card.html`,
      `list-card.html`
- [ ] `P3 · VERIFY · XS` — Feed `hreflang="en_US"` should be BCP-47 `en-US` (cosmetic) —
      emitted by jekyll-feed, so first check whether it's fixable via config/override or is
      an upstream issue.
- [ ] `P3 · AUTO · XS` — JSON-LD publisher is an `Organization` named "Akshay Bhalotia"
      (jekyll-seo-tag default; semantically a person). Low value — note only, likely wontfix.

## E. Performance — P2 · AUTO (same mechanical PR)

- [ ] `P2 · AUTO · S` — **`avatar.png` is 180 KB** for a ≤96px circle, loaded on every
      page — resize/re-encode to ~10 KB (WebP or small PNG). `assets/img/avatar.png`
- [ ] `P2 · AUTO · XS` — Fonts served with `cache-control: max-age=0,must-revalidate` —
      add a Netlify `[[headers]]` block with long-lived/`immutable` caching for
      `/assets/fonts/*`. `netlify.toml`

## F. Analytics — new scope (blocked on tool pick + account signup)

Hard requirements: **$0**, **hosted** (no self-hosting), **no cookies / no fingerprinting /
no PII** — consent-banner-free under GDPR/ePrivacy. Site constraints: proudly
**zero-external-JS and no-JS-first**, personal-blog traffic, Netlify hosting. (Dropped for
cost: Netlify Analytics $9/mo — the only truly zero-JS server-side option; Plausible/Fathom —
paid-only hosted.)

- [ ] `P2 · INPUT · —` — **Pick a tool** (research done, decision + signup are Akshay's —
      account creation can't be done autonomously):

  **GoatCounter — recommended.** Open source; hosted tier free for personal,
  non-commercial use (this site qualifies).
  ✚ Cookie-less, no fingerprinting, consent-free by design.
  ✚ **No-JS pixel mode** — an `<img>` beacon keeps the no-JS-first story honest (JS-off
  visitors get counted too); optional ~3.5 KB script on top for referrers/screen sizes.
  ✚ Data exportable; self-hosting exists as an exit hatch. ✚ Single dev, clear privacy
  policy. ✖ Utilitarian dashboard. ✖ Donation-supported — sustainability is the real risk.
  ✖ Pixel mode = pageviews only, no custom events.

  **Umami Cloud (free tier)** — open source, hosted free tier (~100k events/mo, ~1-year
  retention). ✚ Much nicer dashboard; custom events (Resume clicks, short-link usage);
  cookie-less. ✖ External ~2 KB script, **no no-JS fallback**. ✖ Free-tier limits can
  change; the cloud tier is the company's funnel to paid.

  **Cloudflare Web Analytics** — free, hosted, cookie-less, from a company that isn't
  going anywhere. ✚ Zero cost, no caps. ✖ Site isn't behind Cloudflare → beacon-JS-only,
  deliberately weak visit dedup (approximate numbers), no custom events, minimal
  dashboard. A "rough pulse" fallback, not a first pick.

  (Also looked at: Counter.dev — pay-what-you-want, extremely minimal; PostHog free tier —
  generous but product-analytics-grade script, overkill. Neither beats the three above.)

  **Recommendation: GoatCounter** — the only free hosted option that respects the
  no-JS-first principle (pixel beacon); its weaknesses (plain dashboard, no events) don't
  matter at this traffic level. If custom events + a prettier dashboard win out, switch to
  Umami Cloud; the implementation below keeps the swap to a one-include change.

- [ ] `P2 · AUTO · S` — **Implementation once picked** (tool-agnostic): add to
      `_includes/` behind a `site.analytics` config flag, production-env only
      (`JEKYLL_ENV`), so dev/preview builds don't pollute counts; if script-based, proxy
      first-party via `_redirects` and add the domain to the link-check ignore list;
      verify the no-JS experience still renders clean (pixel `<img>` needs `alt=""` +
      `aria-hidden`).
- [ ] `P3 · AUTO · XS` — Add a one-line privacy note to the footer or Contact
      ("cookie-less, privacy-friendly analytics by X") — honest and on-brand; no banner
      needed.

## G. Design judgment calls — P4 · INPUT (discuss before changing)

All of these are deliberate-tradeoff territory — none should be changed autonomously.

Color:
- [ ] `P4 · INPUT · M` — **Light theme has zero accent color** — interactivity is signaled
      by position/weight only, and gruvbox-colored code blocks now outrank headings as the
      most colorful content on post pages. Consider one restrained gruvbox accent (aqua or
      burnt orange) for interactive elements only: link underlines, active pill, Resume arrow.
- [ ] `P4 · INPUT · M` — **Dark theme is "dim", not dark:** canvas `#4f4c47` is mid-grey;
      near-black sidebar becomes the heaviest region (figure-ground inverts vs light
      theme); light beige cards glow on it. Decide: true dark (canvas toward ~#2a2724,
      cards a step above) or embrace dim deliberately. AA holds either way (~7.6:1 body).

Typography:
- [ ] `P4 · INPUT · S` — **Radon on every heading breeds fatigue** — reserve it for the h1
      (and the 404 numerals); set section headings in Neon bold (or Krypton). One-line
      component change once decided.
- [ ] `P4 · INPUT · S` — **Hero stack is costume-heavy:** Radon + 86-char full-sentence h1 +
      5s typewriter + caret blinking forever, ~half the mobile viewport. A short punchy h1
      fixes this and the B-bucket intro rewrite together; consider stopping the caret a few
      seconds after typing ends.
- [ ] `P4 · INPUT · S` — **Mono prose tax:** ~71 chars/line at 18px is fine, but long
      essays in all-mono will fatigue — either keep posts short/structured or revisit
      `.rich` face later. Note: measure is 48rem (768px), wider than the 640–720px
      originally requested (drifted from 42rem in PRs #18–31); 44–45rem is the compromise
      if ~10 words/line still wanted.
- [ ] `P4 · INPUT · S` — **Mobile body text:** 18px mono at 390px ≈ 28 chars/line —
      consider `text-base` below the `desk:` breakpoint.
- [ ] `P4 · INPUT · M` — Hierarchy leans on size alone (meta = smaller `ink/70`, card
      titles = bold body size) — the Monaspace weight axis is underused.
- [ ] `P4 · INPUT · S` — **Desktop first-visit shows an ✕ badge** (menu open by default →
      badge offers "close" before the visitor has opened anything). Defensible; revisit if
      it tests badly.

## H. Minor nits — P3/P4 (kept for completeness)

- [ ] `P4 · INPUT · S` — Featured card with no `image` is ~60% empty surface — if any
      featured post lacks an image the card design collapses; consider a compact no-image
      variant. `_includes/featured-card.html`
- [ ] `P4 · INPUT · XS` — Contact "Find me elsewhere": 7 badges in a 2-col grid leaves
      Steam as an orphan cell — fine, but a 7th/even item or single column would tidy it.
- [ ] `P4 · INPUT · XS` — Dark mode: inline-code chips and category chips are
      dark-on-mid-grey — noticeably quieter than light mode. AA-passing; purely a
      prominence question.
- [ ] `P3 · INPUT · XS` — `/work/feed.xml` is a valid Atom feed with zero entries —
      harmless, but tied to the Work dead-end decision (bucket B): if Work hides from nav,
      decide whether the feed link hides with it.

## Positives worth preserving (context for future changes)

Warm palette identity in both themes; resolved fixed-sidebar layout (fluid width, holds at
1280/1440/wide); solid mobile menu; the 404 page pattern; dotted Resume arrow; chip system;
per-block code copy buttons; skip link; one-h1/clean heading order; labelled icon links;
reduced-motion handling; brotli + zero external JS; valid JSON-LD + dual Atom feeds.
