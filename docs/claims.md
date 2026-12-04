# Claim register — beyonvital.com

Every factual statement the site (pages, metadata, JSON-LD, emails) makes about Beyon Vital, LLC, with its source. Source files live in `assets/source/` (git-ignored).

**Sources**

- **Flyer**: `assets/source/beyon_vital_flyer_old.jpg`, the client's tri-fold flyer.
- **Text A**: `assets/source/Screenshot_20260913-125318_WhatsApp.png`, a client WhatsApp thread from 2026-09-13.
- **Text B**: `assets/source/Screenshot_20260913-125321_WhatsApp.png`, the same thread, continued.
- **Logo**: `assets/source/beyon_logo.png`.
- **Brief**: the project brief from the site operator. This is not the client; items sourced only here should be confirmed with the client.

Copy lives in `lib/content.ts`. If a statement is not listed here, it should not be on the site.

## Identity and contact

| Claim | Where | Source |
| --- | --- | --- |
| Business name "Beyon Vital, LLC" | Everywhere, JSON-LD `name` | Flyer (title panel, mission, vision) |
| Brand line "Beyon Vital Residential Group Home" (tagline "Residential Group Home", replacing "Community Services") | Header, footer, logo files (`logo-full.png`, OG image), email header, web manifest, JSON-LD `alternateName`, both print flyers | Logo (original tagline); client request relayed by the operator, 2026-09-13 (tagline changed to "Residential Group Home") |
| Phone (804) 366-3442 | Header CTAs, footer, contact, emails, JSON-LD `telephone` | Flyer ("Contact us") |
| Email beyonvitalllc@gmail.com | Footer, contact, emails, JSON-LD `email` | Flyer ("Contact us") |
| Address 8120 Clovertree Ct, North Chesterfield, VA 23235 | Footer, contact, locations, emails, JSON-LD `address` | Flyer ("Contact us") |
| Website beyonvital.com | Canonicals, emails, OG image | Text A 11:36 (proposed) and Text B 11:48 ("That name is fine") |

## Mission, vision, values

| Claim | Where | Source |
| --- | --- | --- |
| Mission statement (verbatim) | Home, Services hero (first sentence), Residential page and Richmond page (second sentence), FAQ | Flyer "OUR MISSION" |
| Vision statement (verbatim, including "clients lives") | Home, Richmond page | Flyer "VISION" |
| Home hero "Bringing positivity and remarkable services into our clients' lives" | Home `h1` | Paraphrase of the Flyer "VISION" |
| Core value: effective tools, strategies, and services needed to improve the lives of our clients | Home, Residential page, Richmond page | Flyer "CORE VALUES" |
| Core value: personalized goals to meet the specific needs of mature and young adult clients | Same | Flyer "CORE VALUES" |
| Core value: a healthy mindset and a positive future for each client | Same | Flyer "CORE VALUES" |
| Clients are mature and young adults | Services, FAQ, footer blurb, descriptions | Flyer (mission, core values) |
| Services are therapeutic, behavioral, and psycho-educational | Services, meta descriptions, JSON-LD `description` | Flyer (mission) |

## Residential group home

| Claim | Where | Source |
| --- | --- | --- |
| "A safe and comfortable environment" | Home, Our Home, Residential page, Tour page | Flyer "OUR HOME" |
| 4 beds | Same, Our Home meta title | Flyer "OUR HOME" |
| 3 bedrooms | Same | Flyer "OUR HOME" |
| 1 1/2 bathrooms | Same | Flyer "OUR HOME" |
| Updated appliances | Same | Flyer "OUR HOME" |
| TV area | Same | Flyer "OUR HOME" |
| Hardwood flooring | Same | Flyer "OUR HOME" |
| Outdoor sitting area | Same | Flyer "OUR HOME" |
| Requirements intro "To ensure the comfort of staff and potential residents, you must meet the following criteria:" | Requirements, Our Home, Residential page | Flyer "REQUIREMENTS" |
| Client must be at least 18 years of age | Requirements, Our Home, Residential page, Chesterfield County page, inquiry sidebar, FAQ | Flyer "REQUIREMENTS" |
| Client must have acceptable insurance (no insurers named) | Same | Flyer "REQUIREMENTS" |
| Client must be willing to live with other residents | Same | Flyer "REQUIREMENTS" |
| "Accepting ID/DD Waivers" (prose: "We accept ID/DD Waivers.") | Site-wide: last item of the requirements list (Requirements, Our Home, Residential page, Chesterfield County page, inquiry sidebar, Resources), FAQ answers about requirements; main print flyer Requirements list; Community Engagement flyer "Our Home" card. No other waiver, Medicaid, or licensure claims | Client request relayed by the operator, 2026-09-13 ("at the bottom for requirements can you put accepting ID-DD Waivers") |
| The service is called "Residential Group Home" | Service page title and URL; main print flyer heading (middle panel); Community Engagement flyer middle panel (both replacing "Beyon Vital Community Services") | Brief, then confirmed by the client 2026-09-13 ("put Residential Group Home right at the top in the middle") |
| Photos on the site are of this home | Our Home carousel, photo grids, Location page, JSON-LD `image` | Text A 11:28 ("I will send you the pictures") and 11:37 (photos sent) |

Photo alt text describes what is visible in each picture (for example "queen bed", "stamped concrete patio"). It makes no claims beyond the images themselves.

## Community Engagement

| Claim | Where | Source |
| --- | --- | --- |
| "A service similar to day support for individuals" | Community Engagement page, inquiry page, FAQ, meta descriptions | Text B 11:49 |
| Hours 9am–3pm (no days of the week given, so none shown) | Same, JSON-LD `hoursAvailable` (opens 09:00, closes 15:00) | Text B 11:49 |
| Includes community outings | Same | Text B 11:52 |
| Includes volunteer work | Same | Text B 11:52 |
| Includes life coaching | Same | Text B 11:52 ("etc." is not expanded) |

## Service areas (Brief)

| Claim | Where | Source |
| --- | --- | --- |
| Serves North Chesterfield, VA | `/locations/north-chesterfield-va`, footer, JSON-LD `areaServed` | Flyer (address); page requested in the Brief |
| Serves Chesterfield County, VA | `/locations/chesterfield-county-va`, footer, JSON-LD `areaServed` | Brief — confirm with client |
| Serves the Richmond, VA area | `/locations/richmond-va`, footer, JSON-LD `areaServed` | Brief — confirm with client |

## SEO and AI-answer surfaces (2026-10-21)

No new facts. These surfaces only recombine claims sourced above:

| Surface | Claims used |
| --- | --- |
| `answerSummary` (home hero description, `/llms.txt` summary): "Beyon Vital, LLC is a residential group home in North Chesterfield, VA, for mature and young adults, with therapeutic, behavioral, and psycho-educational support. We also offer Community Engagement from 9am–3pm, and we accept ID/DD Waivers." | Business name, address locality, brand line, clients, services, Community Engagement hours, ID/DD Waivers |
| New FAQs (FAQ page, service pages, location pages, all with FAQPage JSON-LD): ID/DD Waivers, number of beds, areas served, touring, Community Engagement location | Requirements + ID/DD Waivers; home features; service areas (Brief); tour flow (site operations); "From the same North Chesterfield location we also offer Community Engagement" (existing North Chesterfield page copy) |
| `/llms.txt` (generated by `lib/seo/llms.ts` from `lib/content.ts`) | Everything in `lib/content.ts`; never hand-written |
| Meta titles and descriptions | Same claims; "4-bed" = "4 beds" (Flyer) |

`scripts/seo.test.ts` fails if `/llms.txt` mentions licensure, round-the-clock care, Medicaid, years of experience, or testimonials.

## Family guides, waiver page and local agencies (2026-11-02)

No new facts about Beyon Vital. These surfaces add **public facts about Virginia rules and agencies**, each tied to an official source read on 2026-11-02 and listed on the page:

| Surface | What it says about Beyon Vital | Public facts and sources |
| --- | --- | --- |
| `/faq/<slug>` guides (8, data in `lib/guides.ts`) | `atBeyon` box only: name, address, phone, residential group home, 4 beds / 3 bedrooms / home features, 18+, acceptable insurance, live with other residents, "We accept ID/DD Waivers", Community Engagement "similar to day support", 9am–3pm, outings / volunteer work / life coaching | 12VAC30-122-30/-240/-250/-260/-310/-320/-380/-390/-530, 12VAC35-105-20, Code of Va. § 63.2-100, 22VAC30-120-10 (law.lis.virginia.gov); DMAS DD Waivers page; DBHDS Service Selection Guide (11.19.25) and Navigating the DD Waivers; DSS assisted living page; VACSB directory; Chesterfield County DD Services |
| `/dd-waiver-group-home-richmond-va` | Same Beyon facts as above (requirements, home features, address, ID/DD Waivers, Community Engagement, tour flow) | Same sources: CL waiver covers group home residential; per-day tiered payment; six-licensed-bed limit; one waiver at a time; waiting list by urgency; CSB contacts |
| Location pages: "DD waiver help in …" block (`lib/local-resources.ts`) | "Beyon Vital accepts ID/DD Waivers" | Chesterfield CSB (804) 748-1227 and ZIP 23235 in its area (VACSB); Chesterfield DD Services 804-717-6642 (chesterfield.gov); RBHA and Henrico MHDS (VACSB) |

Rules kept on these pages:

- The guides describe Virginia's waiver services. They never say Beyon Vital is licensed, is an enrolled provider of a named waiver service, or that its Community Engagement is the waiver service of that name. The client's own description stays "a service similar to day support for individuals".
- The waiver page never connects the home's 4 beds to the six-licensed-bed rule (that would imply a licensed capacity).
- `scripts/seo.test.ts` checks every guide: title ≤60, description 140–160, ≥2 sources all on official domains, related links resolve, and the `atBeyon` text has no licensure, Medicaid, round-the-clock, price, or credential wording.
- Re-read the sources and bump `reviewed` in `lib/guides.ts` when you edit a guide.

## Other providers block on /resources (2026-11-09)

No new facts about Beyon Vital. The "Other providers we know" section on `/resources` describes three other providers, using only what each one's own live site says (read 2026-11-09). It never calls them partners, never mentions licensure, waivers, Medicaid or payment, and never implies shared ownership or referrals.

| Statement | Source |
| --- | --- |
| At Home Family Services: adult group home in North Chesterfield, VA; supportive living for adults 18+ with developmental disabilities; serves Chesterfield County, Richmond, Midlothian and Colonial Heights | athomefamilyservices.com home page (H1 and hero text) |
| Unity Care: supported living, community participation and employment supports for people with intellectual and developmental disabilities in Knoxville, TN; the Tennessee provider directory lists it for Anderson, Blount, Knox, Loudon and Sevier counties | unitycareknoxville.com home and services pages (served from the Vercel project `unitycare-site`) |
| Lighthouse Rehabilitation Center: drug and alcohol rehab in Midlothian, VA, with a partial hospitalization program for adults; its family guide covers self-care, learning options and patient contact | lighthouserhc.com home page and /faq/how-to-help-a-family-member-with-addiction |

## Site operations (not client facts; confirm before launch)

| Statement | Where | Note |
| --- | --- | --- |
| Tours can be requested ("we will follow up to schedule") | `/tour`, header and footer CTAs, home hero | The brief kept the tour flow from the source codebase. The client has not said they offer tours. |
| "We will follow up at your preferred contact time" | Inquiry forms and success pages | Describes the form workflow |
| Optional email updates opt-in | Inquiry, tour, and contact forms | Feeds the subscriber list used by admin email blasts. Single opt-in (the person is already contacting us); stored with `consent_source = inquiry_form_checkbox:<form>` |
| Newsletter headline "Get updates from Beyon Vital" | Floating card (desktop), bottom sheet (mobile), band above the footer | Describes the sign-up, not the business |
| Newsletter copy "News, community engagement updates and announcements from Beyon Vital, LLC." | Same, confirmation email, `/newsletter/confirm` | Names content types only. Makes no promise of frequency, offers, or health information. Community Engagement is sourced above (Text B) |
| "We’ll email you a link to confirm. Unsubscribe anytime." | Under every newsletter form | Describes the double opt-in flow below. Every blast carries an unsubscribe link and RFC 8058 one-click headers (`lib/email/service.ts`) |
| "This link expires in 7 days." | Confirmation email, expired-link page | `CONFIRM_TOKEN_TTL_MS` in `lib/subscribers.ts` |

## Newsletter consent flow

1. The visitor submits `POST /api/subscribe` (email, optional first name). The endpoint checks a honeypot, a 3-second minimum time on the form, and a per-IP rate limit, then normalizes and validates the email.
2. The subscriber row is created or kept as `pending`, with a random confirm token. Only its SHA-256 hash and a 7-day expiry are stored. One short transactional "Confirm your subscription" email is sent (HTML plus text, no user-supplied text). Pending addresses get at most one email per 10 minutes.
3. `GET /newsletter/confirm?token=…` (noindex) sets `status = active`, `confirmed_at`, `consent_at`, and `consent_source = double_opt_in:newsletter_<widget|sheet|footer>`.
4. The response is identical for new, pending, already-active, and suppressed addresses, so the form never reveals who is on the list. Bounced and complaint addresses are never mailed. An unsubscribe that happens after a link was issued overrides that link.
5. Blasts go only to `status = active`, non-archived subscribers (`listSubscribersForBlast`). Pending, unsubscribed, bounced, and complaint rows are excluded.
| "Please do not include medical details…" | Every form, Resources, FAQ | Privacy policy for a non-HIPAA stack, not a claim about care |

## AI-generated lifestyle images

These paths hold AI-generated lifestyle images:

- `public/images/people/hero.webp`
- `community-outing.webp`
- `life-coaching.webp`
- `volunteer.webp`
- `staff-care.webp`

The "Illustrative image" caption was removed at the operator's request on 2026-09-13. Alt text describes the scene only. Copy and alt text must still never present these people as Beyon Vital staff, residents, or activities.

## Deliberately not claimed

Removed from the source codebase, or never added:

- round-the-clock or overnight support
- a developmental-disability or other diagnosis focus
- licensure or license numbers
- Medicaid, waivers, private pay, or named insurers
- trained or credentialed staff, direct support professionals, staff names
- medication support
- placement-process steps and timelines
- testimonials, ratings, years in business, statistics
- social media profiles
- Midlothian and Colonial Heights pages
- opening hours for the residence
- geo coordinates
