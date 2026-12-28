# SPOTLY ELARA 75

A lightweight, responsive, ChatGPT-style AI chat web app for Malayalam and English.

## Deployment

This repository is connected to the Cloudflare Pages project `elara75-chat`.
Every push to `main` triggers a production deployment automatically.

## Frontend

- Static HTML, CSS and JavaScript; no build step required.
- Chat requests are sent to the existing Elara Worker endpoint.
- Chat sessions are stored locally in the browser for this initial version.

## Current scope

The first milestone is the chat interface and existing chat API integration. Image and video generation/editing, account sync, and server-side chat history are separate milestones and are not represented as complete yet.
