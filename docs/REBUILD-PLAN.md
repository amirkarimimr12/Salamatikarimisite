# Salamat Karimi Website — Rebuild Plan

## Project principles
- Build a new professional Persian RTL website in an isolated branch.
- Keep the current production site and its Git history intact until the replacement passes acceptance tests.
- Prefer free/static hosting and avoid paid services unless essential.
- Do not collect or store sensitive medical information.
- Describe the operator accurately as a health educator/therapeutic practitioner; do not imply physician status or promise treatment outcomes.
- All consultation messages must be reviewed and sent by the visitor; never send automatically.

## Audit baseline (2026-11-22)
- Existing website repository: `amirkarimimr12/Salamatikarimisite`
- Default branch: `main`
- Existing website is a static Persian RTL page in `index.html`.
- Existing Netlify configuration publishes the repository root (`publish = "."`).
- `scripts/netlify-ignore.sh` prevents Eitaa automation-only changes from triggering website builds.
- Existing consultation form opens WhatsApp, but does not include a separate consent checkbox. The optional free-text field should be removed or replaced with a warning not to submit medical details.
- A Git backup branch was verified: `backup/pre-rebuild-2026-11-22`.

## New site goals
1. Brand and service introduction.
2. Trustworthy educational library about reproductive health.
3. Clear service descriptions and visitor journey to consultation.
4. FAQ and contact information.
5. Search-engine-friendly pages and analytics using privacy-conscious free tools.
6. Responsive, accessible, fast Persian RTL experience.

## Proposed information architecture
- Home
- About
- Services
- Consultation request
- Education / Articles (categories and article detail pages)
- FAQ
- Getting started / follow-up pathway
- Contact
- Privacy policy and educational disclaimer

## Proposed technical direction
- Evaluate Astro static generation first; use a lightweight static architecture unless the audit identifies a genuine need for a server.
- Keep content in Markdown/MDX or another maintainable content format.
- Use GitHub for version control.
- Compare Cloudflare Pages and Netlify free tiers before choosing production hosting.
- Preserve the existing domain; do not alter registrar or DNS settings during development.
- Keep deployment configuration isolated from Eitaa automation.

## Acceptance criteria
- Correct Persian language, RTL layout, keyboard navigation, and mobile/tablet/desktop layouts.
- No broken links or missing assets.
- Consultation form validates name, phone, topic, and explicit consent.
- WhatsApp message is URL-encoded, opened for visitor review, and never auto-sent.
- No sensitive medical details are requested or stored.
- Clear success/instruction message is visible even if popup opening is blocked.
- SEO metadata, sitemap, robots.txt, canonical URLs, and structured data are correct.
- HTTPS and custom domain are verified before launch.
- Production site remains unchanged until user approves final cutover.

## Execution gates
### Gate 1 — Audit and backup
- Complete Netlify project/deploy/domain audit.
- Complete public DNS/WHOIS checks and compare against the Iranic account state.
- Create and verify an independent downloadable source archive.
- Record baseline build/deploy information.

### Gate 2 — Design
- Approve page map, visual system, navigation, and homepage wireframe.

### Gate 3 — Build
- Implement the new site on this branch.
- Add article content model and reusable components.

### Gate 4 — QA
- Run build, link, responsive, accessibility, form, privacy, and SEO checks.

### Gate 5 — Launch
- Deploy to preview only.
- Obtain explicit approval before connecting production domain or replacing the live site.
