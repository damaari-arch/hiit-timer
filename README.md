# HIIT Timer — v12.2 technical reference

## Purpose
A standalone HIIT timer for desktop, phone and tablet. Independent of Vocabulary. Two circular clocks show the current interval and total session time. Total clock can count up or down. Round plan has individually editable workout and break times. Airbike 15 is 8 rounds of :15 work / :45 rest (8 minutes with final break).

## Project links
- Live application: https://damaari-arch.github.io/hiit-timer/
- Source: https://github.com/damaari-arch/hiit-timer
- Hosting: https://github.com/damaari-arch/hiit-timer/settings/pages
- Deployments: https://github.com/damaari-arch/hiit-timer/actions
- Database: https://supabase.com/dashboard/project/dddexhvfznujswnptmha
- Auth redirects: https://supabase.com/dashboard/project/dddexhvfznujswnptmha/auth/url-configuration

## Use
Select a library workout and Load. Move items with up/down arrows. Save custom workouts by name. Last-loaded workout is restored. Start, pause/resume, skip and reset control the timer. Settings contains preparation, beep, voice, vibration, repeat sets, inter-set recovery, final break, wake lock and account controls. Export a JSON backup before major changes.

## Architecture
GitHub Pages publishes static files from main/root. index.html contains HTML, CSS and JavaScript. No server runtime is necessary. Browser local storage holds the plan, settings and library; authenticated Supabase REST requests synchronize the same state between devices. The public frontend uses a publishable key only; never commit secret/service-role keys or passwords. The Supabase table public.hiit_user_state has a UUID primary key referencing auth.users, JSONB state, revision and updated_at. RLS limits reads, inserts and updates to the owning authenticated user. Anonymous access is denied. Running timers are local, not synchronized. Sync runs after edits, on reconnect/focus and periodically when visible, except during active sessions. Revision-conditional writes prevent silently overwriting newer data; conflicts pause and request confirmation. Export a backup before accepting a remote replacement. Sign-out leaves local data on the device.

## Authentication
Create account with confirmation; verify email if required. Sign in with registered email and password. Forgot password requests a recovery email through Supabase. Open the recovery link and enter matching new passwords, then sign in again. Signed-in change requires current password. Expired or revoked sessions require fresh sign-in; transient network failures preserve local workouts. Recovery email delivery depends on Supabase email configuration and free service restrictions; end-to-end email recovery is not yet verified. Keep redirect URLs restricted to this application. Do not share passwords or recovery links.

## PWA and mobile
Open the HTTPS URL in Safari on iPhone/iPad, Share > Add to Home Screen (on some versions use the browser menu). In Chrome/Edge look for Install app in the address bar or menu. manifest.webmanifest defines standalone display, start URL, scope and icons. sw.js caches the app shell and icons, serves cached files offline, and isolates cache names from Vocabulary. Native PNG icons are 192 and 512 pixels, plus SVG fallback. Apple touch icon uses the 192px PNG. First successful online load is required for offline operation. Update available button activates a waiting worker only after user confirmation; no reload during active workout, sync or recovery. Refresh after deployment if needed. Browser audio and wake-lock behavior vary; locked-screen/background audio is not guaranteed.

## Design
Dark background #0b1020, icon background #151b2b, light background #f5f7fb. Phase colors: preparation #fbbf24, workout #34d399, break #38bdf8, final countdown #fb7185, completion #a78bfa. Responsive layout and full-screen workout mode retain large clocks; settings are separate from training controls.

## Maintenance and release procedure
1. Back up workouts and retain prior commit as rollback point.
2. Edit source on a branch when possible; test before merging.
3. Validate JavaScript syntax, manifest, cache asset paths, timer accuracy, pause/skip/reset and input bounds.
4. Test sign-up, sign-in, sign-out, password recovery/change, invalid links and expired sessions. Never use production credentials in tests.
5. Test cross-device sync and simultaneous changes; retain local data on conflicts.
6. Increment service-worker cache version when shipping a new release; check install/update/offline behavior.
7. Verify Pages workflow success, then test actual site on desktop, iPhone and iPad.
8. Verify RLS and review Supabase advisors after schema changes. Stay within free-plan limits.

## v12.2 status and acceptance
Implemented: native PNG icons, update prompt, versioned cache, canonical JSON comparison, session expiry handling, password field clearing. User confirmed baseline v12 synchronization. Live v12.2 password recovery email, password change, simultaneous edits, offline reload, installation and mobile timing remain acceptance tests. No additional paid services authorized. No changes to Vocabulary.
