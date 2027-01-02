# Turu Crown

A Norwegian and English presentation website for the Turu Crown rental property
on Turufjell. The direct booking form lets guests request dates and extras,
then receive a personal reply from the owner by email or phone. Guest name,
email and phone number are required when submitting an enquiry. Only the owner
receives an automated email notification. The owner records agreed stays and
blocks their dates manually; there is no payment collection.
The last enquiry step displays a compact, sentence-case cancellation-policy section and
one required checkbox accepting both the terms and contact/message processing.
New enquiries retain the accepted terms version. Check-in is from 16:00 and
checkout by 12:00. Owner-supplied cancellation terms are full refund more than
60 days before check-in, 50% at 30–60 days, and none below 30 days.
The shared footer lists both phone numbers and info@turucrown.no under Contact us,
with compact labelled phone and email links in both languages.
The header keeps the original mountain/wordmark artwork and renders its two
subtitles as larger, crisp live text for readability on phones and desktops.
Desktop navigation uses white Cormorant Garamond lettering (22–26px), with a little
more space between links, directly on the homepage video and interior-page headers
without a separate menu panel. It wraps on smaller laptop screens,
keeping every page link accessible. The logo
keeps “EXCLUSIVE MOUNTAIN LODGE” on one line and “TURUFJELL · NORWAY” below it.
An SVG luminance-to-alpha filter removes the source logo's black backing without
changing its artwork, so the video remains visible around its white symbols.
Menu typography matches the owner's Chalet 1551 reference: semi-bold
Cormorant Garamond, natural letter case and normal tracking. Its official Latin
font is hosted locally in `public/fonts` with the SIL Open Font License; the phone
menu presents the same links as a centred vertical list.
Rent starts at NOK 15,000 per day for up to 24 guests. Each guest above 24
adds NOK 750 per day, up to 29 guests. Easter 22–30 March 2027 starts at
NOK 16,000 per day with the same extra-guest rule. Mandatory final cleaning is
NOK 6,000 per stay, and the combined bed linen and towel package is NOK 350
per person for up to 29 people. The selected stay shows a full price breakdown.
The owner still needs to specify the winter holiday rate and deposit terms.

## Get started

Use Node.js 24 and npm. From the project folder:

```sh
npm ci
npm run dev
```

Open http://localhost:3000 (or the address printed by Next.js).
On Windows, use `npm.cmd` if PowerShell blocks `npm.ps1`.

The selected website design is the multi-page mountain-retreat presentation:

- `/` — the main entrance. The background film uses a preloaded still extracted
  from its first frame, so loading does not briefly show the living-room photo.
  The cabin page uses the same opening still; the video files are unchanged.
- `/cabin` — cabin story, room photo gallery with full-screen viewing, FINN and Airbnb review carousels, and facilities overview.
- `/bedrooms` — Rom in Norwegian and Rooms in English, with bedroom photos and room details.
- `/materials` — wood, surface treatment, and interior material story.
- `/gallery` — 67 photos filtered by Alle, Hytta, Oppholdsrom and Soverom (All, Cabin, Living space and Bedrooms in English), with full-screen viewing. Source originals are unchanged, except for the requested sunny ski photo edit. See `docs/organized-gallery.md` for source folders and original-photo hosting requirements.
- `/location` — maps, driving distances, public transport, and arrival guidance.
- `/3d-tour` — three floor plans in a shared natural-material style, with Norwegian/English labels inside the drawings, floor selection and full-image viewing first, followed by the walkthrough introduction and interactive Matterport tour. See `docs/floor-plans.md` for sources and rendering notes.
- `/meetings` — company retreats and meeting facilities.
- `/turufjell` — outdoor experiences, with an activity guide at `/turufjell/activities`.
- `/booking` — calendar, combined linen and towels, price breakdown and direct enquiry.
- `/booking/owner` — private price calendar, owner inbox, approval and date blocking.
  Upcoming recorded stays and confirmed bookings can be edited there, including
  their name, dates, guest count and agreed total price. The owner can record
  the number of linen-and-towel sets and an internal note for a stay; these
  details are private and do not recalculate the agreed price.
- The owner's **Statistikk / Statistics** tab shows approximate browser sessions,
  page views, daily totals, popular pages and booking/phone/email/navigation clicks
  from 12 November 2026 or for the last 7, 30, 90 or 365 days. Existing statistics
  remain available through the previous period choices. Only the authenticated
  owner can read it.
- `/admin` — owner sign-in with username and password, accessed directly without a public navigation link. The old `/login` address redirects here.
- `/forgot-password` — request an owner password reset by email when production email delivery is configured.

Legacy `/concepts/retreat` addresses permanently redirect to the corresponding short addresses. Other retired concept addresses redirect to the homepage.

Phone and tablet layouts use `src/app/mobile.css`, loaded after the desktop and
booking styles. Below 900px, the shared header has an accessible expandable menu
while language selection and booking remain visible. Editorial photographs keep
their full proportions, image/text sections stack, and the booking fields use one
column on phones. Content, typefaces, colours and original image assets are retained.
The homepage and cabin films retain their complete 16:9 frame on phones and
tablets, with the existing copy underneath so it cannot obscure the cabin.
Mobile floor-plan views use the original PNGs with tighter viewports around the
lower floor and loft. The loft initially shows the entire drawing, including the
mezzanine in its original position. An explicit mobile enlarge/show-whole button
enables horizontal scrolling only when requested. The main-floor and desktop views stay unchanged.

After signing in, the owner can select one night or a range (both dates included)
and save a nightly price for up to 24 guests, or restore the original prices.
Changes are stored in booking storage and require no website edit or deployment.
In the owner price calendar, gold with a red underline marks reserved nights;
custom prices alone do not change the day colour. Selected nights are dark while editing.
Guest totals use these prices plus the existing extra-person and extras charges;
already submitted enquiries keep their quoted prices. Production use still needs
the storage and account setup described below.

Online enquiries use private Supabase storage and Zoho Mail EU notifications to
info@turucrown.no. Storage, owner email delivery, manual reservations and a private
Cloudflare backup/isolated restore were verified on 7 November 2026.
See [booking setup](docs/booking-setup.md) for local preview, production maintenance
and tests. The booking calendar does not synchronize with FINN.
The owner-provided FINN reservations for November and December 2026 and owner
holds for 12–14 January and 11–12 March 2027 are recorded as unavailable nights
in the booking calendar, including the last listed night. The former 22–23
January hold has been removed. New reservations must still be added manually.

## Private statistics

Visitor statistics start when tracking is published; previous visits cannot be
reconstructed. The separate private Cloudflare D1 database is configured through
the `ANALYTICS_DB` binding in `wrangler.jsonc`; initialize it with
`analytics/schema.sql`. It stores only a random per-event retry ID, Norwegian
calendar date, allowlisted public page, click category and session-start flag.
No names, emails, IP addresses, query strings or referrers are stored. Events are
kept for up to 365 days and older events are removed on the next recorded visit.
A browser-tab timestamp estimates sessions with a 30-minute inactivity boundary;
it is not a count of unique people. New tabs can count separately. Signed-in owner
traffic and known bot user agents are excluded, while blocked tracking can cause
undercounting. Local preview data stays in memory and clears on server restart.
The statistics database is independent of booking records and backup storage.

Google Analytics is separately controlled by visitor consent. See
`docs/google-analytics.md` for the booking funnel, privacy safeguards, required
Google account settings and local verification before publication.

## Commands

- `npm run dev` — local development with live updates.
- `npm run build` — production build.
- `npm start` — serve the production build after building.
- `npm run lint` — ESLint.
- `npm run typecheck` — generate route types and check TypeScript.
- `npm run test:booking` — date validation and reservation conflict tests.
- `npm run check` — lint, booking tests, typecheck, and production build.

The regional location map uses MapLibre with an OpenFreeMap road style. The
`predev` and `prebuild` hooks copy its worker and shared module from the installed
package into `public/maplibre/`; these generated files are not committed. Road
and place styling lives in `public/maps/regional-style.json`. To regenerate that
style from its public base, run `node scripts/generate-regional-map-style.mjs`.

## Files

- `src/app/` — pages, layout, global styles, and a 404 page.
- `src/content/site.ts` — Norwegian and English property content.
- `public/images/` — photographs from the property listing.
- `AGENTS.md` — guidance for the owner's agent.

Public pages allow indexing and following links through `src/app/layout.tsx`.
Each public page declares its own canonical URL under `https://turucrown.no`;
the root layout supplies only the base URL so private pages do not inherit a
homepage canonical. Admin, owner, password recovery/reset and private conversation
pages retain explicit `noindex, nofollow`. `public/robots.txt` permits crawling,
including crawling excluded pages to read their noindex tags.

`src/app/sitemap.ts` generates the static `/sitemap.xml` metadata route with
the 12 public canonical pages, including the public privacy policy. It uses
only `https://turucrown.no` URLs and excludes admin, owner, password, login,
private conversations and retired redirects. `public/robots.txt` advertises
the sitemap while retaining its crawling rules. No guessed modification dates
are included. Update the sitemap when adding or removing public indexable pages.

After building, run `npm start -- --port 3001` and, in another terminal,
`npm run test:indexing -- http://localhost:3001` to check the rendered HTML and
HTTP headers for every public and private page, redirects, robots.txt and the
sitemap's XML, content type and exact public URL list.
To deploy an approved fix, commit and push it to the connected GitHub branch;
Cloudflare runs the configured build and deploy commands below. A successful
build alone does not verify live indexing: run the same indexing check against
`https://turucrown.no` after deployment, then use Search Console's live URL
inspection to confirm the restriction is gone and request indexing.

## Cloudflare deployment

Cloudflare deployment uses the committed `wrangler.jsonc`, `open-next.config.ts`
and exact OpenNext/Wrangler versions in `package-lock.json`. This avoids running
an automatic migration and downloading an unpinned adapter during deployment.
OpenNext 1.20.6 supports this project's Next.js 16.3.5; update and verify them
together when changing versions.

Workers Builds settings for the connected repository:

- Build command: `npm run build:cloudflare`
- Deploy command: `npm run deploy`
- Non-production version command: `npm run upload`
- Root directory: `/`

`npm ci` installs the locked dependencies. The Cloudflare build command runs the
normal Next.js build and packages its output into `.open-next/`; deploy and
upload use that prepared output. `npm run preview:cloudflare` previews the
prepared Worker locally. Generated Worker output is excluded from Git, lint
and TypeScript source checks. Keep `grandcabin` as both the Worker name and
`WORKER_SELF_REFERENCE` service; the existing Images binding is retained.
Next.js explicitly excludes `.booking-data` and the local owner-access file
from server traces. Build, preview, upload and deploy commands also inspect the
prepared package and stop before publication if either private path is present.
Cloudflare builds additionally refuse local `.env` files because OpenNext would
embed their values. Use a clean checkout for manual production builds and keep
production configuration in Cloudflare bindings and secrets.
`public/.assetsignore` also excludes the local-only, oversized source photos
from direct uploads; tracked previews and byte-preserving original pieces stay
available as described in `docs/organized-gallery.md`.

Do not add preview credentials to Wrangler or enable real booking as part of
deployment maintenance. Production booking still needs the setup above.
