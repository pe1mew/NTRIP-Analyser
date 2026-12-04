# Play data safety — the declaration, question by question

**Two listings, two declarations.** They differ in exactly one answer,
and that answer is the reason the two editions exist as separate
listings at all.

Transcribe this into the Play Console. Google's wording changes; where
it has, **follow the console and correct this file**, but do not change
an answer without changing the thing it describes.

Sources: `design/telemetry.md` (nothing is collected, and why),
`android/design/editions.md` (what pro transmits and when),
`docs/privacy-policy.md` (what the user is told), `design/tls.md` and
`design/work-items/archive/tls-rollout.md` (TLS shipped 3.8.0; what that does
-- and deliberately does not do -- to the answers below).

---

## What the app actually does with data

Everything below follows from these four facts. If one of them stops
being true, the declaration is wrong.

1. **There is no server.** No analytics SDK, no endpoint belonging to
   the author, no background activity of any kind. What Play Console
   reports about installs and crashes is Google's own collection, not
   ours, and is not declared here.
2. **Credentials and configuration stay on the device**, encrypted at
   rest, and are sent only to the caster the user typed in — to log in
   to it.
3. **Free never transmits a position it did not get from the user.**
   Location is read on the device for the sky view. The GGA a network
   mountpoint receives is the fixed position the user typed, picked on a
   map, or took from the station's own sourcetable entry.
4. **Pro can transmit this phone's position** to that caster, about
   every ten seconds during a run, after an explicit one-time agreement
   naming the caster, and only for mountpoints that ask for a position.

---

## Section 1 — Data collection and security

| Question | Free | Pro |
|---|---|---|
| Does your app collect or share any of the required user data types? | **No** | **Yes** |
| Is all of the user data collected or shared by your app encrypted in transit? | *(not asked)* | **No** |
| Do you provide a way for users to request that their data is deleted? | *(not asked)* | **No** |

**Why "No" for free.** The only data leaving the device goes to the
caster the user configured, at the moment they tap Run, which is Play's
*user-initiated transfer* exemption: the user actively initiates it and
is aware the data goes to that third party. Nothing else is transmitted
anywhere.

**Why "Yes" for pro**, on the same reasoning that would have allowed
"No": the live position is arguably exempt too — the user ticks a
switch, agrees to a dialog naming the caster, and starts the run. We
declare it anyway. A tool that measures other people's infrastructure
should be the last thing on the phone to take an exemption for
transmitting a location, and a user comparing the two listings should
be able to see the difference that the paid edition actually makes.

**Why "No" to encryption in transit — still, after TLS (2026-08-25).**
TLS shipped in 3.8.0, both editions, and the answer does not flip:
the form asks whether **all** shared data is encrypted in transit, and
TLS is a per-connection choice the user makes caster by caster. A
plain-text run remains a permitted path, so the honest binary answer
remains **No** -- the form describes the worst permitted path, not the
best available one. (An earlier version of this file, and a session
note of 2026-08-25, said the answer would become "Yes" when TLS
landed; that was optimism about a binary form.) What TLS does change:
the in-app disclosure now follows the checkbox, and the free-text
context in the console may say that TLS is available and verified on
every connection where the caster offers it. The answer flips only if
TLS ever becomes required or default-on -- a product decision nobody
has taken.

**Why "No" to deletion requests.** The developer holds nothing to
delete. Everything is on the user's device and goes with the app when it
is uninstalled — which the privacy policy says in those words.

---

## Section 2 — Data types

### Free

**No data types are declared.** Work through the categories and mark
every one *not collected, not shared*:

Location · Personal info · Financial info · Health and fitness ·
Messages · Photos and videos · Audio files · Files and docs · Calendar ·
Contacts · App activity · Web browsing · App info and performance ·
Device or other IDs.

### Pro

One type is declared. Everything else is marked *not collected, not
shared*, exactly as for free.

| Field | Answer |
|---|---|
| Data type | **Location → Precise location** |
| Collected | **No** |
| Shared | **Yes** |
| Processed ephemerally | No |
| Required or optional | **Optional** — the user can decline and the app works |
| Purpose | **App functionality** only |

**Collected "No", shared "Yes"** is deliberate and is the honest shape
of it: the position is not gathered *by us* — there is nowhere for it to
go — it is passed to a third party the user nominated. Ticking
"collected" would imply a server that does not exist.

**Purposes not to tick**, and they are all absent for a reason:
Analytics, Advertising or marketing, Personalization, Account
management, Developer communications, Fraud prevention.

---

## Section 3 — Security practices

| Practice | Answer |
|---|---|
| Data is encrypted in transit | **No** (pro; not asked for free) — see Section 1: TLS is opt-in per connection, and "all" means all |
| You can request that data be deleted | **No** |
| Committed to follow the Play Families Policy | **No** — a professional measurement tool, not directed at children |
| Independent security review | **No** — there has been a review (`design/security-review.md`), but it is the author's own, and claiming otherwise would be a lie about its independence |

---

## Questions the form does not ask, and the answers if it is ever asked

- **Caster username and password.** Sent to that caster to log in, as a
  browser sends a password to the site the user typed. Stored encrypted
  on the device. Not declared, on the user-initiated exemption; if a
  reviewer ever disputes it, the honest declaration would be *Personal
  info → User IDs, shared, optional, app functionality* — and the answer
  would be the same in both editions.
- **An imported RINEX navigation file.** Copied into the app's private
  storage and never transmitted. Not declared.
- **Satellite positions from the phone's GNSS.** Held in memory while a
  view is open, never stored, never transmitted in either edition.

---

## Location permissions declaration — Minimum Scope Location

**Due 27 January 2027**, both apps (Google Play developer update,
received 2026-12-04): from then on Play enforces on any app that holds
`ACCESS_FINE_LOCATION` without a declaration, whatever its target SDK.
In the console: *Monitor and improve → Policy and programs → App content
→ Location Permissions*. A 60-day self-extension can be requested there.

**Not yet checked:** the form's fields and length limits, and which use
cases Google accepts. The policy page could not be read on 2026-12-04
(the help article tried returned 404). Fit the drafts below to the form;
change the words, never the facts.

**Why coarse location will not do** (`LocationManager` reference,
developer.android.com, read 2026-12-04):
`registerGnssStatusCallback`, all three overloads, read verbatim:
"Requires `ACCESS_FINE_LOCATION`", throwing a `SecurityException` "if the
ACCESS_FINE_LOCATION permission is not present"; coarse is not named. So
the sky view's phone placement has no coarse form at all. Location updates
accept coarse, but then "the exact location will be obfuscated to a
coarse level of accuracy", which would make pro send a network-RTK
service a deliberately wrong position.

**What the code does** (2026-12-04): one permission, `ACCESS_FINE_LOCATION`,
in the shared manifest; no `ACCESS_BACKGROUND_LOCATION`. Asked when the
sky view is first opened (`MainActivity.kt`, `openSky`), or in pro when
the user turns on the live position after consenting (`Dialogs.kt`).
`PhoneGnss` starts with the app's main screen once granted and stops
with it.

**The form's first question** (*Op gebruikers gerichte functies*, read
from the console 2026-12-04) is a list of ticks. Proposed, pending
Google's own definitions under *Meer informatie*: free *In de buurt
zoeken* and *Overig*; pro those two and *Live locatie bijhouden*, the
last only if its definition covers sending your position to a service
during a run rather than sharing it with other people. *Netwerkdiagnose*
means a phone's own network, not a GNSS service; *Navigatie* would claim
routing, which the app does not do.

Ticked 2026-12-04: *In de buurt zoeken* and *Overig* for both apps,
*Live locatie bijhouden* left off. *Overig* opens a box of at most 500
characters for the other functions only; the nearby mountpoints are
already the tick. Free (384 characters):

> Sky view: a GNSS base-station measurement tool. It places the satellites a station tracks in the sky using this phone's own GNSS receiver, read through Android's GnssStatus API, which requires ACCESS_FINE_LOCATION; coarse location cannot provide it. Asked only when the user opens the sky view. Data stays on the device, in memory: never stored or transmitted. No background location.

Pro (473 characters):

> 1. Sky view: satellites a station tracks are placed using this phone's own GNSS receiver (GnssStatus API, which requires ACCESS_FINE_LOCATION).
> 2. Network RTK check: the RTK service computes corrections for the user's position, sent as an NMEA GGA sentence. Only after explicit, revocable consent, and only to the caster the user configured, during a run. A coarse position would give corrections for the wrong place. Never stored or sent elsewhere. No background location.

**Reden voor exacte locatie** (at most 4000 characters): why coarse is
not enough. It says plainly that the nearby mountpoints would work at
coarse accuracy, because they would, and rests the case on what would
not. Free (1261 characters), then pro (2067):

> NTRIP Analyser measures GNSS base stations: the reference stations that surveyors and RTK receivers use for centimetre-level positioning. ACCESS_FINE_LOCATION is needed for one reason that coarse location cannot meet.
>
> Sky view. The app shows which satellites a station tracks and where they stand in the sky. It places them with this phone's own GNSS receiver, through Android's GnssStatus callback (LocationManager.registerGnssStatusCallback). Android grants that callback only with ACCESS_FINE_LOCATION; with ACCESS_COARSE_LOCATION it is not available at all, so the sky view could not place a single satellite from the phone. The app uses the satellites' positions, not the user's position, for this view.
>
> What coarse location would be enough for, and is not the reason: the list and map of nearby mountpoints, sorted by distance from the user, would work at coarse accuracy. That position is shown only and never leaves the device.
>
> Scope. The permission is asked when the user first opens the sky view, not at launch; the station check itself works without it. Nothing location-related is stored or transmitted, and the app does not request background location.
>
> The app targets Android 16 (API level 36), so the location button does not apply to it yet.

> NTRIP Analyser Pro measures GNSS base stations and network RTK services: the correction services that surveyors and RTK receivers use for centimetre-level positioning. ACCESS_FINE_LOCATION is needed for two reasons that coarse location cannot meet.
>
> 1. Sky view. The app shows which satellites a station tracks and where they stand in the sky. It places them with this phone's own GNSS receiver, through Android's GnssStatus callback (LocationManager.registerGnssStatusCallback). Android grants that callback only with ACCESS_FINE_LOCATION; with ACCESS_COARSE_LOCATION it is not available at all.
>
> 2. Network RTK check. A network RTK service computes its corrections for the position the user sends it, as an NMEA GGA sentence: it builds a virtual reference station there, or picks the physical station nearest to it. With ACCESS_COARSE_LOCATION, Android deliberately blurs the position to a coarse level of accuracy, so the service would compute corrections for a place where the user is not. The check exists to measure exactly this: whether the service accepts the user's position and how far its reference position is from the user, as the user drives from one station's area to the next. A blurred position would make every one of those measurements wrong. The position is sent only after the user explicitly agrees in a dialog that can later be revoked, only to the caster the user configured, and only during a run. Without that consent, a position the user types is sent instead.
>
> What coarse location would be enough for, and is not the reason: the list and map of nearby mountpoints, sorted by distance from the user, would work at coarse accuracy. That position is shown only and never leaves the device.
>
> Scope. The permission is asked when the user first opens the sky view, or turns on the live position after agreeing to send it. The position is never stored or sent anywhere other than the configured caster, and the app does not request background location.
>
> The app targets Android 16 (API level 36), so the location button does not apply to it yet.

The mountpoint map and list centre on the phone's fix where there is
one, display only (`MountMap.kt`, `MonitorService.displayPosition`):
both editions, so both declarations say so.

### Free — draft

> NTRIP Analyser is a measurement tool for GNSS base stations, the
> reference stations surveyors and RTK users connect to. Its sky view, a
> core screen, shows the satellites a station tracks and places them in
> the sky with this phone's own GNSS receiver, read through Android's
> GnssStatus API. That API requires ACCESS_FINE_LOCATION; coarse
> location cannot provide it. The permission is asked only when the user
> first opens the sky view, not at launch, and the station check works
> without it. Where the phone has a position, the caster's mountpoints
> are also listed and mapped by distance from the user, nearest first.
> Satellite data and the phone's position stay on the device, in memory
> while the app is open: never stored, never transmitted, and no
> background location is requested.

### Pro — draft

> NTRIP Analyser Pro is a measurement tool for GNSS base stations and
> network RTK services, used by surveyors and RTK users. Precise location
> serves three core functions.
>
> Nearby mountpoints: the caster's mountpoints are listed and mapped by
> distance from the user, nearest first. This position stays on the
> device.
>
> Sky view: the satellites a station tracks are placed in the sky with
> this phone's own GNSS receiver, read through Android's GnssStatus API,
> which requires ACCESS_FINE_LOCATION. The permission is asked when the
> user first opens this view, not at launch.
>
> Network RTK check: a network RTK service computes corrections for the
> user's own position, and the mountpoint requires that position as an
> NMEA GGA sentence. Only after the user explicitly agrees, in a dialog
> they can later revoke, does the app send this phone's GNSS position,
> and only to the caster the user configured, during a run, for
> mountpoints that ask for a position. A coarse position would make the service compute
> corrections for the wrong place, which is exactly what this check
> measures. Without consent or permission, a position the user enters is
> sent instead.
>
> The position is never stored or sent anywhere else, and no background
> location is requested.

## Before every submission

Read this list before touching the form; each item is a way the answers
above could quietly stop being true.

- [ ] **Any new dependency?** An SDK that phones home makes its
      collection ours to declare. There is none today, and
      `androidx.security-crypto`, kotlinx-serialization and Compose do
      not transmit anything.
- [ ] **TLS landed 2026-08-25 and the answer stayed "No"** -- it is
      opt-in per connection, and the form's "all" means all. Re-answer
      only if TLS becomes required or default-on.
- [ ] **Has anything new left the device?** A shared report, a crash
      uploader, a "send us your log" button — none exist, and each would
      need declaring.
- [ ] **Does the privacy policy still match this page?** They are two
      statements of one fact and must never disagree.
- [ ] **Free's answer is still "No".** If free ever transmits a position
      the user did not set, that is a different app and a different
      declaration.
