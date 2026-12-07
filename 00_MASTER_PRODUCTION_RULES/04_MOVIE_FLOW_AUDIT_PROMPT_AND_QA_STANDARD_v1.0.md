# Movie Flow audit-first, prompt and QA standard v1.0
7 December 2026 | Current reusable technical schema, derived from legacy v4.5 source 01 §§2–3, source 03 §4 and approved fresh-shoot/dual-format direction. Not an executable scene prompt, no generation permission. Applicable only after final asset reconciliation, model/voice tests, timing and shot approval.

## Phase 0: shot specification
Stable ID S001-M01-SH001-T01; source script revision and scene, timeline/day, intended edit duration, coverage type, 16:9 master/9:16 derivative requirement, cast actually visible, audible speaker(s), shot purpose, previous approved state and next expected state, environment/prop IDs and hashes/versions, exact dialogue slice and measured duration. Character/set approval required. Distinguish still references, clip IDs, entity IDs, voice profile IDs and audio media IDs. Record actual platform/model/mode, available reference types/count, nominal duration and cost from account. No old rates, model IDs or hard-coded backend fields.

## Phase A: audit-first gate (schema)
Do not generate, spend credits or invoke generation. Review:
1. Audio role and mouth discipline: actual visible speaker vs off-screen VO/phone, measured dialogue with natural cadence, pre/post handles; silence where required, room tone without baked music. Separate narrator audio by default. No old speech clip as voice clone unless supported and tested.
2. Blocking/posture and cinematic continuity: positions, gaze, screen direction/180-degree axis, entrances/exits, shot size and movement, match previous and next action; landscape ensemble permitted only with approved composition/reference feasibility. Plan portrait crop-safe action or separate essential coverage.
3. Structural/location lineage: authoritative geometry, materials, relative furniture and room connections, time/weather/lighting; check conflicts between references.
4. Wardrobe/props/accessories: positive identity detail, sleeve/neck/wrist state, day-specific clothing, object custody, first/end state, readable documents editor-controlled.
5. Living performance: natural expression, breathing, blinks and motivated movement; one manageable dramatic action per take, no repetitive action loops, appropriate end hold; avoid forcing fixed timestamps unrelated to duration.
6. Model/reference binding: current model/mode and cost; only supported typed attachments, minimal coherent refs, no off-screen tags creating extra people, verify voice ID type. Historical two-input practice is a test hypothesis not a universal cap.

Mandatory gate output: six findings, risk/feasibility verdict (PASS / REVISE / BLOCKED), verified available inputs and costs with unknowns explicit, proposed shot specification, intended usable duration, QA plan, alternative if infeasible. User approval required before generation; a prompt instruction alone cannot guarantee an agent will not spend credits. If UI cannot stage an audit without generation, audit outside generator. No automatic retakes.

## Phase B: production prompt structure (unfilled reusable fields)
- [MOVIE / SCENE / SHOT / TAKE / SCRIPT VERSION]
- [MODEL / MODE / VERIFIED DURATION / ASPECT / RESOLUTION / CREDIT COST]
- [VISIBLE CAST / APPROVED APPEARANCE / WARDROBE / ACCESSORY STATE]
- [AUTHORITATIVE LOCATION / LIGHT / GEOMETRY / PROP IDS AND CUSTODY]
- [CAMERA / FRAMING / SCREEN DIRECTION / EYELINE / MOVEMENT / PORTRAIT SAFE ACTION]
- [START STATE at t=0 / ACTION AND EXACT AUDIO CUE / END STATE AND HOLD]
- [AUDIO ROUTE: ON-SCREEN LIVE DIALOGUE, SILENT AMBIENCE, EDITOR VO OR PHONE / EXACT LINE IF LIVE / PRE-POST HANDLES / CLEAN ROOM TONE]
- [SELECTIVE CONSTRAINTS / ATTACHMENT MANIFEST / EXPECTED OUTPUT]

Use seconds.decimals (e.g., t=5.5 s) or unambiguous timecode, no legacy notation confusion. No blanket static tripod or single-person rule. Intentional wide shots, reverse angles and motivated camera movement require capability tests. If silent, omit spoken text and speech references; inspect mouth and audio after render. At 125 wpm, 8s with 1s pre-roll + 1s end handle allows ~12.5 words; 10s allows ~16.7, illustrative only. Actual dialogue timing controls cut points, not forced acceleration. Extend or split thoughtfully. Editor builds legible fictional inserts and licensed soundtrack separately. No promise of guaranteed adherence.

## Phase C: seven-point QA, expanded for movie
1. Geometry/background and light: compare references and preceding/following shots, no teleporting architecture.
2. Character identity, wardrobe, anatomy/accessories: all visible actors, correct ages and body states.
3. Blocking, gaze, screen direction, acting and camera: match axis, performance progression, framing.
4. Prop states, hand contact, edge glitches and temporal defects: opening/closing frames, morph, reversals, text and custody.
5. Voice, pronunciation and audio quality: correct words/timbre, no clipped syllables, duplicated speech, noise/drone, unwanted score, room tone continuity.
6. Lip-sync and mouth discipline: visible speaker matches line, silent listeners and VO actors remain silent, no unintended movement.
7. Root cause, correction and disposition: accepted usable in/out, trim/mute/alternate audio if safe, exact defect and evidence, residual risk; no guarantee claims.

Additional release checks: 16:9 composition and intended portrait crop/alternate, frame rate/cadence, resolution, audio levels, subtitle safe areas, rights and editorial context. Record QA against actual clip with timestamped observations; do not claim frame-by-frame or listening review when tools/data cannot support it. Status: ACCEPT / ACCEPT WITH EDIT / HOLD / RETAKE / REJECT. Record user approval and actual charged credits. One take at a time until evidence supports batching. Keep failures and original source hashes; never overwrite approved assets or raw takes. Do not produce a new prompt before agreed correction.

## Current test matrix (planning only)
After assets are reconciled, test landscape identity+environment, two/three-character staging and reference competition, macro prop state, silent acting with editor narration, exact live dialogue/pronunciation, first/end states, portrait reframe. Compare candidate current models by accepted usable seconds per credit and QA quality. Record model/version, resolution, aspect, duration, references, rates, attempts and outputs. Stop on failure; no spend authorized here.
