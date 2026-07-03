# Corporate Profile Website Development — Fresher Edition

## Project Overview
A single-page corporate website for **Outpro.India** that presents the company's services, portfolio, team, and testimonials. This version keeps the original brief's structure and pages but scopes the tech stack, integrations, and performance targets to what a fresher (student / entry-level developer) can realistically design, build, and deploy solo.

## Core Pages (unchanged from original brief)
1. **Home** — hero banner, services overview, key metrics, testimonials preview, featured portfolio, CTA buttons.
2. **About Us** — company story, mission/vision, team section.
3. **Services** — list of services, each with a short description.
4. **Portfolio / Case Studies** — project cards with images and short descriptions.
5. **Testimonials** — client quotes.
6. **Contact** — simple form (name, email, message).

*(Blog, Careers, and Partner Program are left as "coming soon" placeholders rather than built out — that's the scalability the original brief asks for, demonstrated as intent rather than implementation.)*

## Technical Specifications — Fresher Scope
| Area | Original Brief | Fresher Version |
|---|---|---|
| Front-end | React.js / Next.js or Vue/Nuxt | **React.js** (Create React App or plain React, no Next.js, no SSR) |
| Back-end | Node.js / Python / PHP | **None required** — static site; contact form UI only (no server processing) |
| CMS | Custom WordPress theme | Not used |
| Database | MySQL/PostgreSQL/MongoDB | Not used — content is hard-coded in components |
| Performance | <2.5s load, PageSpeed 90+/95+, CDN | General responsiveness + reasonably light assets; no formal PageSpeed audit required |
| Hosting | AWS/GCP/Azure/Vercel | **Vercel or Netlify free tier** (one-click deploy from GitHub) |

## Design & UI/UX
- Custom color palette and type scale (no unmodified template).
- Fully responsive: mobile, tablet, desktop.
- Design can be planned directly in code/Figma at a basic level — a full separate Figma handover isn't required for a fresher submission.

## Integrations — Fresher Scope
- **Skip**: GA4, Search Console, CRM, live chat, Mailchimp (all optional/advanced in the original brief).
- Contact form can be wired later to a free service like Formspree if a working submission is wanted, or left as UI-only for the project demo.

## Deliverables
1. Source code in a public GitHub repository.
2. Live deployed link (Vercel/Netlify).
3. Short README: tech stack used, pages built, how to run locally.
4. This brief, as the "requirements → scope" documentation piece.

## Objective Recap
Build a clean, responsive, multi-section React website for Outpro.India that covers every page in the original brief, using a stack and toolset appropriate for a fresher's first major project — without the enterprise integrations, performance SLAs, and backend/CMS work a professional vendor engagement would require.
