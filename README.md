# Tetset — AI Website Testing

Tetset is a responsive website-quality and testing workspace concept. Enter a website URL to explore a simulated scan report covering security, performance, accessibility, SEO, links, and forms.

## Features

- Interactive landing page with animated hero artwork and responsive layout
- Theme toggle and mobile-friendly navigation
- URL-entry flow with an illustrative scan progress sequence
- Severity-ranked findings and category-level quality scores
- Demo user workspace with testing, insights, and tools
- Demo owner workspace for platform-level overview
- Simulated charts, activity, and quality telemetry

## Demo limitations

**This repository currently contains a front-end demo, not a production scanner.** Scan results, charts, activity, and sign-in are simulated in the browser. The URL entered is used to generate sample findings; Tetset does not crawl or test the target website.

The demo sign-in is also simulated and stores its session in browser local storage. No real account is created and no password is sent to an authentication service. A production release needs a server-side crawler/scanning service and real authentication/database infrastructure (for example, Supabase).

## Run locally

No build step is required. Open `index.html` in a browser, or serve the repository with any static web server.

## Deploy on Netlify

This is a static site. For a Git-connected Netlify site, configure:

- **Build command:** leave empty
- **Publish directory:** `.`

A push to the connected branch (usually `main`) should trigger a Netlify deploy automatically. Confirm that the site publishes the repository root.

## Tech

HTML, CSS, and vanilla JavaScript, with external CDN-loaded GSAP and Three.js libraries plus Google Fonts.

## Repository

https://github.com/abhishek-singh-devs/Tetset
