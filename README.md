# Versalo — Landing Page

A production-quality, single-page marketing site for **Versalo**, a (fictional) SaaS product that
translates a Shopify store into 30 languages in one click.

**Live site:** https://soewal19.github.io/versalo-landing-page/

---

## Project overview

A static, dependency-free landing page built to demonstrate clean front-end engineering:
semantic HTML5, a mobile-first responsive layout, an accessible client-side signup form, safe
analytics, technical SEO and Core Web Vitals optimization.

Page sections:

1. Sticky header with the Versalo brand and primary navigation.
2. Hero — headline *"Sell in 30 languages by Friday"* + primary CTA.
3. Three benefit blocks (Global Reach, Consistent Brand Voice, Faster Market Expansion).
4. A single **Starter** pricing card — **$19/month**.
5. Signup section with a validated Name/Email form.
6. Footer.

The primary CTA scrolls to the signup form (`#signup`).

> All product claims are qualitative and contain no invented testimonials, logos or statistics.
> Versalo is a fictional product created for this technical assessment.

## Technologies

- **HTML5** — semantic, accessible markup.
- **CSS** — a single inline `<style>` block using custom properties, `clamp()` fluid typography and
  CSS Grid. Inlined (rather than an external file) to remove a render-blocking request and improve
  LCP on a single-page site.
- **Vanilla JavaScript** — ~55 lines, no framework, no build step.
- **No third-party runtime dependencies.** Fonts are the system UI stack; the favicon is an inline
  SVG data URI. The only network request is the page itself.
- **GitHub Actions + GitHub Pages** — zero-cost deployment automation.

## Local execution

No build step is required. Open `index.html` in a browser, or serve the folder over HTTP:

```bash
# Python 3
python -m http.server 8080
# then open http://localhost:8080/
```

```bash
# or Node.js
npx serve .
```

A local HTTP server is recommended so that `canonical`/Open Graph URLs and `smooth` scrolling
behave exactly as in production.

## Project structure

```
.
├── index.html                 # the entire site (markup + critical CSS + JS)
├── assets/
│   └── og-image.png           # 1200×630 social preview image
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml         # GitHub Pages deployment automation
```

## Signup form behavior

The form is a **front-end demonstration**. There is no backend and no lead storage — nothing is
sent to a server or a CRM, and the UI states this explicitly.

Validation rules:

| Field | Rule |
|-------|------|
| Name  | Must not be empty or whitespace-only |
| Email | Must be non-empty and match a valid email pattern |

Implementation details:

- Custom validation runs on `submit` (the form uses `novalidate` so we can render our own
  field-level messages while keeping native `required` / `type="email"` semantics).
- Each error is rendered **next to its own field** in a `<p>` referenced by `aria-describedby`.
- Invalid input sets `aria-invalid="true"` on the field and moves focus to the **first** invalid
  field. The page never reloads.
- Errors clear as soon as the user starts typing in a flagged field.
- On success the form locks (`submitted` flag + disabled controls) so it cannot fire twice, and a
  message is announced through an `aria-live="polite"` status region (`role="status"`).

## Analytics event

The data layer is initialized once, before anything else, in the document `<head>`:

```js
window.dataLayer = window.dataLayer || [];
```

On a **successful, valid** signup exactly one event is pushed:

```js
window.dataLayer.push({event: "generate_lead", plan: "starter"});
```

Guarantees:

- Fires only on a valid submission — never on button clicks, never on invalid submissions.
- Fires at most once per successful submission (guarded by the `submitted` flag).
- It is the only `generate_lead` event in the codebase.

Verify in the browser console after a successful submit:

```js
window.dataLayer   // → [{ event: "generate_lead", plan: "starter" }]
```

## SEO configuration

- **Title:** `Versalo — Translate Your Shopify Store into 30 Languages`
- **Meta description:** mentions Shopify translation into 30 languages.
- **Open Graph:** `og:title`, `og:description`, `og:image` (+ `og:image:width/height/alt`),
  `og:url`, `og:type`, `og:site_name`.
- **Twitter:** `summary_large_image` card.
- **Canonical:** absolute production URL — `https://soewal19.github.io/versalo-landing-page/`.
- **Social image:** `assets/og-image.png`, 1200×630 PNG (Versalo branding + the main headline),
  stored locally in the repo and referenced by its absolute production URL.

All metadata uses the real production URL — no placeholder domains.

## Deployment

The repository ships with [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which
builds and publishes the site to **GitHub Pages** on every push to `main` (and on manual dispatch).

One-time setup:

1. Push the repository to GitHub.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.

   (Or via the CLI: `gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow`.)

3. Push to `main`; the workflow uploads the repository contents and deploys them.
4. The site is served at `https://<owner>.github.io/<repo>/`.

## Testing procedure

Because the page is static, testing focuses on the form logic, responsiveness and metadata.

### Functional tests (signup form)

| # | Case | Expected |
|---|------|----------|
| 1 | Empty name | "Please enter your name." next to the field, focus moves to Name |
| 2 | Whitespace-only name | Same as above |
| 3 | Invalid email (`a@b`) | "Please enter a valid email address." next to the field |
| 4 | Empty email | "Please enter your email address." next to the field |
| 5 | Valid name + email | Success message shown, no reload |
| 6 | Successful submission | Exactly one `generate_lead` push |
| 7 | Multiple button clicks | Form locks; no extra events |
| 8 | Repeated submissions | No extra events (guard flag) |

### Responsive tests

Checked at **320 px, 375 px, 390 px, 768 px, 1024 px and 1440 px**: no horizontal overflow,
correctly stacked benefits/pricing, CTAs fit the viewport, no element wider than the viewport.

### Technical tests

- Browser console has no application errors.
- No broken assets.
- Correct title, meta description, Open Graph tags and canonical URL.
- Exactly one `generate_lead` event for one successful signup.
- Accessible form controls (labels, `aria-invalid`, `aria-describedby`, live region).
- Keyboard-only operation and visible focus states.

### Performance

Measured against the **deployed site** with Lighthouse — the same engine PageSpeed Insights uses —
using mobile emulation and simulated throttling, three consecutive runs:

| Run | Performance | LCP | TBT | CLS | Speed Index |
|-----|-------------|-----|-----|-----|-------------|
| 1 | 94 | 1.3 s | 290 ms | 0 | 1.9 s |
| 2 | 96 | 1.2 s | 210 ms | 0 | 1.7 s |
| 3 | 94 | 1.0 s | 280 ms | 0 | 1.9 s |

Techniques that produced these numbers:

- No web fonts — the system UI font stack is used, so text never waits on a download.
- No third-party scripts; the only network request is the ~7 KiB HTML document itself.
- Critical CSS is inlined, removing a render-blocking request.
- No layout-shifting elements; space is reserved, so CLS stays at 0.
- Expensive compositing removed: `backdrop-filter` and a second background gradient were dropped
  after Lighthouse flagged Style & Layout / paint as the main cost.
- `prefers-reduced-motion` is respected, and animations stay subtle.

Reproduce the measurement:

```bash
npx lighthouse https://soewal19.github.io/versalo-landing-page/ \
  --only-categories=performance --output=json --chrome-flags="--headless=new"
```

Re-run interactively at
[PageSpeed Insights](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fsoewal19.github.io%2Fversalo-landing-page%2F).

## Accessibility

- Skip link to the main content.
- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`).
- Visible `:focus-visible` outlines.
- Form errors programmatically associated and announced.
- Decorative graphics are `aria-hidden`.

## License

Created for a technical hiring assessment. Versalo is a fictional product.
