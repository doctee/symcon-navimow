# Navimow IP-Symcon Module

This repository is the installable distribution root for the Navimow module
developed by the SAEF Navimow case study.

Status: evidence-backed command-expanded private pilot / REST integration.

The module integrates Segway Navimow robotic mowers through the Navimow cloud
REST API. It is not an official Segway Navimow product.

## Scope

### Retained display tracks

The map keeps a separate, revision-bound display history. Midnight and the
rolling telemetry retention window do not erase the last drawable track.
Confirmed docking freezes it; a subsequent fresh Running observation starts
a new display run, but a single point does not replace the previous track.
The legend dates the last recorded edge. An asterisk marks a known bounded
history truncation; the display is not proof of a complete mowing run.

Display storage reuses the bounded track store (64 segments, 2048 points and
512 KiB per working/protected copy; combined envelope at most 1100 KiB).
There is no unbounded archive, fabricated connection across gaps or reuse
across accepted geometry revisions. Already evicted paths cannot be recovered.
The new attribute is additive; existing telemetry and analytics state are not
migrated, cleared or filtered. The mower marker uses the current position
path, independently of the protected display.

This is deliberately not a standstill detector. Stationary samples, pauses,
fault states and unknown states remain in the original bounded telemetry and
analytics pipeline. Only confirmed docking has special display semantics;
fault/pause/unknown REST states do not end a display run. A future stuck-mower
detector must consume fresh observations before display filtering, retain
bounded episode evidence (first/last observation, gaps, state/error changes),
and distinguish physical standstill from missing telemetry, docking, pauses
and position jitter. Repeated identical samples are useful timing evidence;
silence after power saving is not proof of continuous standstill. No alert,
automatic recovery, mower action or sleep-prevention behavior is enabled here.

Implemented:

- account, configurator and device instances;
- supervised OAuth authorization-code setup;
- token refresh;
- mower discovery;
- read-only status refresh;
- adaptive 300-second docked and 60-second active-state polling;
- bounded generic polling wake for optional local activity hints;
- battery, online and vehicle-state variables;
- Pause command with fresh Running precondition;
- Resume command with fresh Paused precondition;
- Dock command;
- bounded read-only Pause and Resume verification;
- long-running read-only Dock verification;
- restart-safe Dock verification without command replay;
- bounded token-refresh transport recovery.
- optional, disabled-by-default receive-only MQTT shadow transport;
- bounded position diagnostics using local-map coordinates;
- a privacy-safe retained task observation ledger for inferred zone passes;
- an optional revision-bound local map with REST-authoritative station and
  mower-state colors;
- optional per-zone pass-progress, retained observed-area, freshness and
  evidence-quality variables;
- optional, default-disabled mowing-run distance, active-duration and
  geometric area estimates;
- optional daily, weekly and monthly estimated mowing area plus 7/14-day
  mowing recency per configured zone;
- optional revision-bound subarea projections for later smaller-area
  statistics; and
- an additive edge-to-edge HTML SDK Local Map with pan, wheel/button zoom,
  pinch zoom, Fit, mower follow and per-zone focus.

Not implemented:

- Start;
- Stop;
- MQTT device commands;
- measured or manufacturer-authoritative mowing coverage;
- rain-cause statistics;
- public subarea variables;
- Symcon Store packaging.

## Installation

Use this repository as an IP-Symcon module source:

```text
https://github.com/doctee/symcon-navimow.git
```

Recommended private-pilot procedure:

1. Add the repository in Symcon's module management.
2. Create a `Navimow Account` instance.
3. Configure the OAuth client settings.
4. Run the supervised OAuth authorization flow.
5. Create or use the `Navimow Configurator`.
6. Create a `Navimow Device` instance for the discovered mower.
7. Press `Refresh Status` and confirm that status values update.

The account defaults to a 300-second normal poll interval and a 60-second
active poll interval. Successful `Running`, `Paused`, `Docking` and other known
non-docked status reads select the active interval. A later `Docked` read
returns to the normal interval without changing any device variable or archive
setting.

Optional local automation may call:

```php
NAVAC_WakePolling($accountInstanceID);
```

This opens a bounded three-minute fast-poll window and triggers one immediate
read-only refresh. The caller supplies no mower state. Installation-specific
sensors and ObjectIDs must remain outside this repository.

Mowing analytics is disabled by default. Geometric area and coverage require a
verified positive cutting width and coordinate scale. Results are bounded
diagnostic estimates derived from receive-only MQTT positions, not blade-state
measurements. Week and month totals sum daily unique-cell estimates, so land
mowed on different days counts once per day.

The map statistics show task-observed pass progress and pass area separately
from geometric last-run coverage and weekly area. A pass is labelled current
only while its observation is no more than 300 seconds old, completion has not
been observed, and the fresh REST-derived mower state is active. Older pass
observations retain their date. Unknown geometric results remain explicitly
unknown; pass area is not a substitute for geometric coverage or weekly area.

Tracks use muted colors matched to the mapped surface beneath each line, with
30-35% opacity and rounded, constant 2.3 px strokes. The neutral outside color
does not imply zone ownership. Rendering does not smooth, interpolate or change
recorded points, segment breaks or analytics. Diagnostic markers retain their
semantic colors. The compact toolbar sits 6 px from the top and 16 px from the
left; narrow-screen status notices appear below it.

The geometric reducer accepts MQTT location segments with code 4, supported by
the same-session Running/Docking/Docked correlation in case-study step 90.
This is diagnostic mowing evidence, not a blade-state measurement or a complete
vendor enum. Raw MQTT position codes do not share the REST enumeration: code 1
is not accepted as Running; code 5 (observed return), code 2 (observed dock) and
all other codes are excluded. REST remains the public state authority.

Algorithm version 2 separates corrected aggregates from version-1 results.
Old revisions remain subject to the existing bounded retention policy but are
not projected as current results. The next natural map update recomputes from
retained position segments only; evicted history cannot be reconstructed.
Existing Archive records are not rewritten. Current REST state is never applied
retroactively to historical points.

The module never changes Archive Control logging or aggregation. Existing
logging remains attached to stable variables. Logging for new analytics
variables is an installation-owned operation after a supported module update
and variable-identity postflight.

For private Git installations, update through Symcon's module management after
new commits are published to the repository.

## OAuth Notes

The module currently expects a supervised authorization-code flow.

OAuth credentials are installation-specific. Do not publish or share:

- client secrets;
- authorization codes;
- access tokens;
- refresh tokens;
- raw OAuth callback URLs.

If authentication fails, re-run the supervised authorization flow before
testing commands.

## Seasonal status for local scripts

`NAVAC_GetSeasonStatus($accountID, $stateID)` reads the season state already
configured on the account. It does not poll the mower or change timers.
The JSON response exposes only `mode`, `since`, `applied`, `commandsAllowed`
and `label`. A missing, mismatched or invalid source returns `{}`, including
when no season variable is configured. This does not change the default
behavior of existing installations without seasonal control.

Only a strict boolean `true` for `commandsAllowed` permits a seasonal automation
to proceed to its other checks. Treat missing functions, exceptions and
malformed responses as blocked. Winter, commissioning and incomplete changes
never permit commands. Do not cache a permit across transitions.

## Safe Command Use

Pause, Resume and Dock are the only enabled mower commands.

Before pressing Pause, Resume or Dock:

- keep the mower and docking station in sight;
- keep the area clear;
- keep the official Navimow app available;
- be ready to use the physical stop control if needed.

Resume can begin mower movement and cutting immediately. Confirm that the
mower is visibly paused and that its movement path is clear before pressing
Resume.

The module sends one command per explicit user action and never retries that
write. Pause first requires a current Running status read. Resume first requires
a current Paused status read. After the cloud accepts a command, the module
verifies progress with read-only status calls using a command-specific bounded
deadline.

Expected command result flow:

```text
Accepted -> Pending Verification -> Verified
```

If the mower is already docked, the expected result is:

```text
Already In State
```

## Dock Verification

The Dock verification path treats `Docking` as valid progress.

Timing model:

- initial verification after about 5 seconds;
- read-only polling every 60 seconds while the mower is returning;
- maximum verification window of 15 minutes.

`Verification Timeout` means that `Docked` was not confirmed within the window.
It does not prove that the mower physically failed.

## Pilot Evidence

The command-expanded pilot build has passed:

- deterministic verification-timeout and final-deadline checks;
- deterministic temporary and continuous REST read-failure checks;
- deterministic token-refresh success, rejection and bounded retry checks;
- a supervised Symcon restart while Dock verification was active;
- passive scheduled token refresh with continued status polling;
- three supervised Dock transitions without duplicate command delivery;
- one supervised private and one direct Symcon Pause transition;
- one supervised private and one direct Symcon Resume transition;
- update compatibility checks preserving all eight public variable identities;
- archive continuity checks preserving all five operator-enabled logging streams.

Adaptive polling has additionally passed passive regular-operation evidence:

- seven archived natural `Running -> Docking -> Docked` sequences;
- correlation of departure and dock contact with the optional private power
  hint;
- capture of the short-lived `Docking` state;
- return to the 300-second docked polling cadence;
- no mower command or synthetic Navimow state write during observation.

Physical timeout and deliberate productive cloud failure were not induced.
Those failure paths are covered by deterministic no-network tests.

## Known Limitations

- The module uses an undocumented Navimow cloud API.
- MQTT is receive-only, diagnostic and non-authoritative; REST remains the
  source of public mower state.
- Geometric mowing area can be underestimated by sparse positions and can
  include Running transit where cutting is not independently proven.
- Optional subareas must be rebound when the accepted map geometry revision
  changes.
- Status is REST-polled and may lag behind the official app.
- Optional external wake hints are installation-specific and not distributed.
- Only one mower has direct live transition evidence in this case study.
- The repeated-operation evidence set is intentionally limited.
- OAuth client configuration remains installation-specific.
- Start and Stop remain deliberately disabled.
- Area correlations are hashed diagnostic handles and are not app zone names.
- The module is not approved for broad public release or the Symcon Store.

## Privacy

Do not share logs or payloads that contain:

- OAuth credentials or tokens;
- private device IDs;
- account identifiers;
- raw API payloads;
- garden, map or location data;
- private Symcon object IDs.

## Engineering Documentation

The engineering record for this MVP is maintained in:

```text
case-studies/navimow/
```

The adaptive-polling implementation and passive observation are documented in:

```text
case-studies/navimow/79-adaptive-polling-and-power-hint-implementation.md
```
