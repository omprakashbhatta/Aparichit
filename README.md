# Aparichit — Netlify frontend + live signaling backend

This project is structured for Netlify static hosting plus a separate persistent WebSocket service. Netlify hosts the website; the WebSocket backend must run on Render or another long-lived Node host. A normal Netlify Function is request/response and is not a replacement for a persistent WebSocket signaling server. See Netlify's guidance: https://www.netlify.com/platform/functions/

## 1. Deploy the backend first (Render)
1. Push this project to a Git repository.
2. Create a new Render Web Service from that repository.
3. Set **Root Directory** to `backend`, Build Command `npm install`, Start Command `npm start`.
4. Add a persistent disk mounted at `/var/data`.
5. Set `DATA_DIR=/var/data`.
6. Set `ALLOWED_ORIGINS=https://YOUR-SITE.netlify.app` (comma-separated exact origins; include your custom domain if any).
7. Set a long random `ADMIN_SECRET`.
8. Deploy and copy the service's `wss://...` URL.

The included `render.yaml` can be used as a blueprint; review and set the environment variables in Render.

## 2. Configure and deploy the website to Netlify
1. Edit `site/config.js`.
2. Replace `wss://YOUR-BACKEND-HOST` with your Render WebSocket URL, e.g. `wss://aparichit-signaling.onrender.com`.
3. Commit/push the project.
4. In Netlify, import the repository. Build command can be empty; publish directory is `site`.
5. Or drag the `site` folder into Netlify Drop for the static frontend (the backend still must be deployed separately).
6. Use HTTPS. Browser camera/mic access requires a secure context (HTTPS or localhost).

## 3. Test
Open your deployed site in two different browsers/devices, accept the age notice, allow camera/microphone and press Start matching on both. A match should establish a WebRTC call. Test Next, mic, camera, speaker, flip, chat, report and leave.

## Included working features
- Responsive landing page and matching interface inspired by common random video chat patterns (not copied assets or source).
- Random 1:1 queue and WebSocket signaling.
- WebRTC peer-to-peer video/audio with STUN configuration.
- Mic/camera toggles, camera flip when supported, speaker mute, in-call text chat, next, leave, report and block.
- Country/language/interest/vibe preferences are sent to the backend; current MVP queue is random and does not yet apply preference matching.
- Report thresholds: 5 reports in 30 minutes or 8 in 24 hours create a 24-hour restriction; 40 lifetime reports mark a priority permanent-ban review.
- Simple moderation reports endpoint protected by ADMIN_SECRET: `GET https://BACKEND/admin/reports` with `Authorization: Bearer YOUR_ADMIN_SECRET`; ban endpoint `POST /admin/ban/{socketId}`.

## Critical limitations — do not skip
This is a runnable early MVP, **not a production-safe public random-video platform**.
- Age gate is self-attestation only, not age/identity verification. A checkbox does not prevent minors from accessing the service. Keep the public service closed until robust age assurance, adult-only enforcement and child-safety response processes are in place.
- Socket IDs are temporary identities. Reports/blocks can be evaded by reconnecting; report thresholds are not a reliable account-level system. Implement verified accounts, persistent user IDs, reporter uniqueness, anti-brigading, device/account risk checks, audit logs, moderator review and appeals.
- The block list is browser-local; it is not an account-level cross-device block.
- The report system is a basic threshold demonstrator, not automated nudity detection. No AI content moderation or staffed 24/7 moderation is included.
- No gender filter, translation, friend/social network, profile, subscription, payment, or user verification is implemented.
- WebRTC uses public STUN only. Calls may fail on restrictive networks; configure a TURN provider and add its credentials to the `rtc` ICE server list in `site/app.js`.
- No call recording is enabled. Do not record calls by default. Evidence capture, if added, needs explicit legal/privacy review and clear notice/consent.
- The backend currently uses JSON persistence on the Render disk. For scale, move moderation records, accounts and queues to PostgreSQL/Redis and add distributed matchmaking.
- Add monitoring, backups, DDoS protection, rate limits, abuse detection, security review, privacy policy, terms, legal review and incident-response procedures before public launch.

## Netlify architecture note
Netlify is suitable for the static web client. Live matchmaking requires a continuously connected signaling server; deploy that service separately. Netlify documents the distinction between request/response Functions and long-lived servers/WebSockets here:
https://www.netlify.com/platform/functions/

## Reference product patterns
The interface includes country/language preference controls, quick next, chat and visible report/block/safety controls as common patterns in random video chat services. Review and write your own rules; do not copy a competitor's branding, code or proprietary assets.
