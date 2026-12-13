# Production Delay Checklist

A static, self-assessment landing page for manufacturing teams to identify and prevent production delays.

## What This Is

This repository contains a **static HTML landing page** — a polished, responsive single-page application that serves as a manufacturing lead magnet. It includes:

- **Hero section** with a compelling call-to-action
- **Four pain point cards** covering material shortages, machine breakdowns, production visibility gaps, and communication failures
- **A 15-point interactive checklist** organized into five groups:
  1. Raw Material & Inventory
  2. Production Planning & Scheduling
  3. Machinery & Maintenance
  4. Workforce & Communication
  5. Order Tracking & Customer Communication
- **Gap risk assessment** that calculates unchecked items and assigns a risk band (Low / Moderate / High / Critical)
- **AI automation opportunities** section highlighting how AI can close identified gaps
- **A complimentary 20-minute workflow discussion CTA**
- **A print button** for generating a physical copy of the checklist
- **A disclaimer** noting this is a self-assessment tool

## GitHub Pages Deployment

### How to Enable GitHub Pages

1. Go to this repository's **Settings** tab
2. Click **Pages** in the left sidebar
3. Under **Source**, select **GitHub Actions**
4. Click **Save**

The repository includes a workflow file at `.github/workflows/pages.yml` that automates the deployment process.

### Automated Deployment via GitHub Actions

This repository uses the official GitHub Pages deployment workflow:

- `actions/checkout@v4` — checks out the repository code
- `actions/configure-pages@v5` — configures the Pages environment
- `actions/upload-pages-artifact@v3` — uploads the site (path: `.`)
- `actions/deploy-pages@v4` — deploys to GitHub Pages

The workflow triggers on:
- Push to the `main` branch
- Manual trigger via `workflow_dispatch`

### Workflow Permissions

The workflow requires these permissions:
- `contents: read`
- `pages: write`
- `id-token: write`

## Lead Capture

**Lead capture is not configured for this site.** There is no secure webhook endpoint set up, so no lead forms or contact forms are included. The CTA points to a `mailto:` link as a fallback for scheduling a workflow discussion.

To add lead capture, you would need to:
1. Set up a secure webhook endpoint (e.g., via Zapier, Make.com, or a custom backend)
2. Add a contact form that posts to that endpoint
3. Ensure the form handles CORS and validates submissions

## Disclaimer

This is a simple self-assessment tool. While AI and automation can dramatically reduce production delays, they cannot eliminate every delay. Unforeseen events, supply chain disruptions, and human factors will always play a role.

## License

This project is open source and available for use in manufacturing and operations contexts.
