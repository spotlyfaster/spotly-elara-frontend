# SPOTLY ELARA 75

A responsive AI chat web app for Malayalam and English.

Cloudflare Pages project: `elara75-chat` (GitHub source: this repository, production branch: `main`).

Static HTML/CSS/JavaScript; no build command is required.

## Puter.js chat

Open `/puter-chat.html` for the Puter.js-powered chat interface. It supports streaming responses, selectable models, and local conversation history. It uses the official Puter.js browser SDK and requires the site to be served over HTTP/HTTPS.

Puter follows a user-pays model: the app developer does not need to provide an AI API key, but each user may be responsible for their own Puter AI usage.

The original Elara chat page remains at `/` and is not replaced by this addition.

## Current limitations

Puter chat history is stored in the current browser only. Cross-device sync and shared server-side history are not included in this milestone.
