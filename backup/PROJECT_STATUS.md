# NEXORA AI — Backup and handover notes

Creator credit: Created by Manveer Singh

## Saved website code
- Live GitHub Pages URL: https://paramsingh3883-svg.github.io/nexora-ai-/
- Repository: https://github.com/paramsingh3883-svg/nexora-ai-
- Branch: main
- Main frontend: index.html
- Backup copy: backup/index.html

## Backend connection
- Cloudflare Worker URL: https://yellow-mode-22d1.param-singh3883-f4d.workers.dev/
- Cloudflare dashboard previously used: https://dash.cloudflare.com/f4d75787a2d0e570111398f8c5764806/workers/services/view/yellow-mode-22d1/production
- Frontend sends POST JSON: {"message":"..."} to the Worker.
- Frontend expects a JSON response containing a "reply" (also accepts "response", "text", or Gemini candidates format).

## Current status
- Website frontend code is saved in the repository and duplicated at backup/index.html.
- Current reported problem: NEXORA AI says "out of service".
- The Cloudflare Worker source code was not retrievable through the connected GitHub access, and there is no direct Cloudflare connector available in this chat. Therefore this backup does NOT claim to contain the deployed Worker source.
- Gemini API integration remains unverified. A previously suggested model identifier may be invalid; verify the currently supported Gemini model and endpoint before deploying any Worker changes.

## Resume plan
1. Inspect the current repository and deployed website.
2. Obtain the current Worker source from the Cloudflare dashboard without sharing credentials or secrets in chat.
3. Verify the Worker secret binding name (expected by the previous frontend/backend plan: GEMINI_API_KEY) without revealing its value.
4. Verify current Gemini API model/endpoint and diagnose the exact response/error.
5. Fix and test the live website.

Security: Never commit API keys, passwords, or Cloudflare tokens to this repository. Keep API keys in Cloudflare Worker secrets.
