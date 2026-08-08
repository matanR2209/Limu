# Limu — AI private tutor

Limu is an AI private tutor. This repository is the **UI service** — the first of several planned microservices.

## Current state

The current content is a single static landing page (`index.html`) used for **demand validation**: it presents the product and collects early signups via a waitlist form. It is hosted on GitHub Pages and served from the repo root.

## Waitlist form setup

The signup form is wired to [Formspree](https://formspree.io) but ships with a placeholder ID, so it runs in demo mode (shows the thank-you message without saving anything). To actually collect submissions:

1. Create a free Formspree form and copy its Form ID.
2. In `index.html`, replace `YOUR_FORM_ID` with your ID — it appears in **two places** (the form `action` line and the fetch/demo-mode check).
3. Commit and push; GitHub Pages redeploys automatically.
