# SPOTLY ELARA 75

A responsive ChatGPT-style AI chat web app for Malayalam and English.

Cloudflare Pages project: `elara75-chat` (GitHub source: this repository, production branch: `main`).

Every push to `main` is configured to trigger a Cloudflare Pages production deployment. Static HTML/CSS/JavaScript; no build command is required. Chat calls the existing Elara Worker API. Chat history is currently stored in the browser only.

This is the first chat milestone. Image/video generation and editing, synced accounts, and server-side chat history remain future work.