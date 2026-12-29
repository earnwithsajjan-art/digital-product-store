# AI Income Master — Free + PRO website

## What is included
- Responsive single-page website (existing dark/cyan/purple design retained).
- 50 browser-based tool cards.
- First 15 tools are marked **Free** and use the existing local template generator.
- Remaining tools are marked **PRO** and call `POST /api/generate`.
- PRO requests use `credentials: "include"` so a backend can validate a secure session cookie.
- Starter Kit button retains the existing Razorpay short link. PRO and MAX buttons are intentionally marked as demo until their verified checkout and delivery URLs are supplied.

## Important: PRO is not live until backend setup is complete
This repository is a static GitHub Pages site. GitHub Pages cannot safely store an AI provider secret or independently verify paid membership. Do not add an OpenAI/other provider API key to `index.html`, GitHub public files, or browser localStorage.

Deploy a server-side endpoint at `/api/generate` (or change `PRO_API_ENDPOINT` in `index.html`) that:
1. Verifies a signed-in user using a secure, HttpOnly, Secure, SameSite session cookie.
2. Checks the user's active PRO entitlement in a server-side database/payment record. Never trust a price, plan name, or `isPro` flag sent by the browser.
3. Validates input length and allowed tool names, rate-limits requests, and protects against abuse.
4. Calls the AI provider using an environment variable such as `AI_PROVIDER_API_KEY` stored only in the hosting provider's secret manager.
5. Returns JSON: `{ "output": "generated text" }` with appropriate HTTP status codes.
6. Handles payment confirmation on the server using verified Razorpay signatures/webhooks before activating PRO. A redirect to a success page alone is not proof of payment.

## Deploy on GitHub Pages
Upload/push `index.html` and `README.md` to the repository's published branch/root, then check the GitHub Pages URL on mobile and desktop. Free tools work as browser templates. PRO tools will show a clear setup message until the backend is deployed.

## Before accepting real payments
- Confirm the Razorpay account belongs to you and the Starter Kit checkout amount/product are correct.
- Test successful, failed, cancelled and duplicate payment cases in Razorpay test mode.
- Prepare the actual product files, refund/terms/privacy pages and automated delivery.
- Do not advertise PRO as live until login, entitlement checks, backend generation and delivery have all been tested.
- 
