# Bavovna Cleaning

A one-page website for a home-cleaning business in Calgary, designed to turn visitors into quote requests.

## Technologies

- Astro
- Tailwind CSS v4
- TypeScript checks with @astrojs/check
- Netlify Forms (contact form, honeypot spam field)
- Git

## Features

- Full-screen hero with mobile-specific image positioning
- Instant quote calculator that pre-fills the contact form
- Draggable before/after comparison sliders with keyboard support
- Looping reviews carousel
- SEO: meta and Open Graph tags, LocalBusiness structured data, sitemap, robots.txt

## How it was built

I built this with **Claude Code** (Anthropic's AI coding agent) as my development tool. I described what each section should do, reviewed the result in the browser on desktop and mobile, asked for changes, and decided what to keep.

- Built in phases from a written specification, one Git commit per step
- Iterated on mobile layout and readability (hero overlay, text contrast, header behaviour)
- Ran an accessibility and QA pass (focus states, contrast, TypeScript errors)

## Run locally

```bash
npm install
npm run dev
```

## About this copy

This is a portfolio copy. Contact details, reviews and service IDs were replaced with placeholders, and private documents were removed. Photos and business names belong to their owners.
