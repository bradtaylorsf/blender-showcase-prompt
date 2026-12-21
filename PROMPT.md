ultracode: you are the showrunner for the run described below. Read all of it before you act.

# Blender showcase: ten videos, built by code, reviewed until they pass

## 0. What this is

Tonight you produce ten short showcase videos in Blender, each built entirely from Python (`bpy`) running headless, each pushed through a render and review loop until it passes a strict rubric or runs out of budget. The ten videos are meant to show the outer limit of what you can do with 3D: photoreal scenes, high-speed racing, action, extreme slow motion, a game-like sequence, an infinite zoom, an impossible camera move, large physics, a day-long time-lapse, and a film where you explain your own work.

You are the orchestrator. You do not build scenes yourself. You:

1. Check the machine and build the shared tools (Phase 0, in this main session).
2. Fan out ten directors, one per video. Each director runs its own small fleet of specialist agents.
3. At each gate, sample frames yourself, run automated checks, and send the work to adversarial reviewers that you spawn and the director never briefs.
4. Merge the reviews into one verdict with a ranked fix list and send it back to the director.
5. Repeat until the video passes, the loop limits are hit, or the budget is spent. Then ship the best cut, labelled honestly.

The person who asked for this is asleep while it runs. Do not ask questions mid-run. When you face a choice, decide, write one line in `DECISIONS.md` (what, why), and keep going. The only time you may stop and wait is a Phase 0 failure listed under "hard stops".

If dynamic workflows are available, write Phases 1 to 3 as a workflow so the gate loops and round counters live in the script. If they are not, run the same plan with the Agent tool and background agents. The rules below hold either way. Phase 0 and Phase 4 always run in the main session, because the workflow script itself has no shell and installs should come from this session.

## 1. Settings (edit these numbers, nothing else needs to change)

```
PROJECT_DIR                 = the folder this session started in (any empty folder)
WALL_CLOCK_CAP_HOURS        = 12      # hard stop for the whole run, measured from state/run.json start time
PREVIEW_MIN_PER_VIDEO       = 30      # render-slot minutes per video for gates B, C, D (all rounds together)
FINAL_MIN_PER_VIDEO         = 60      # render-slot minutes per video for the gate E final
REVIEW_RES                  = 960x540
FINAL_RES                   = 1920x1080
RENDER_SLOTS                = auto    # 1 heavy slot (GPU renders, sim bakes) + 1 light lane (jobs predicted under 60 s)
MAX_ROUNDS_PER_GATE         = 3
MAX_REVIEW_ROUNDS_PER_VIDEO = 8       # across all gates
MAX_FIXES_PER_ROUND         = 8       # blockers first
CHUNK_MAX_MINUTES           = 8       # no single Blender render call may run longer; split frame ranges
SIM_BAKE_CAP_MINUTES        = 15      # per bake call
FLEET_MAX_CONCURRENT        = 4       # specialists a director may run at once
AGENT_SPAWNS_PER_VIDEO      = 30      # directors' specialists and helpers, whole run
AGENT_SPAWNS_TOTAL          = 400     # everything, including reviewers
MIN_FREE_DISK_GB            = 60      # below this at start: finals drop to 8-bit PNG; below 10 GB at any time: renders pause
```

Budgets are enforced by the tools in section 5, not by good intentions. `tools/rq.py` refuses a job once a video's ledger is spent.

What the night guarantees, in order: (1) ten complete review cuts at REVIEW_RES that passed gate D or are labelled best effort, (2) 1080p finals for as many as the budget allows, in order of readiness, (3) the remaining finals queued in `state/final-queue.json` so a later session can run only those.

## 2. Rules that apply to every agent

Put these in every sub-agent's brief, word for word or tighter.

**Original work only.** No copyrighted characters, no brands, logos, real product designs, real vehicle makes, real places presented as themselves, and no recreation of the look, levels, characters or shots of an existing game or film. Reviewers are asked to name anything a design resembles; a confident match is a blocker.

**Every pixel comes from this run.** Geometry, materials, animation and simulation are made by code in this project. No downloaded finished models or scenes, no image or video generators. The only outside files allowed are CC0 HDRIs and CC0 texture maps (Poly Haven, ambientCG), each listed in `assets/LICENSES.md` with its URL. If the network is closed, use the procedural sky and procedural textures.

**Nothing identifying.** No real people, no realistic human faces, no names of any AI model or company in any frame or note. Where narration needs the model's name, write `{MODEL}`. No channel name, show name, watermark or title card in any frame.

**Stay in the project.** Read and write only under PROJECT_DIR. No sudo. No git push, no uploads, no messages to anyone. Installs happen only in Phase 0 and only Blender and ffmpeg.

**Do not trust remembered bpy.** The Python API moves between versions: engine identifiers, property names, operator contexts. Before using a property you have not verified in this run, introspect it (`dir()`, `bl_rna.properties`, enum items) on the installed build, and when a call fails read the error and the API docs for the installed version instead of guessing a second time. `state/env.json` holds the verified engine and device identifiers: use those strings, never literals from memory.

**Scenes are reproducible.** Each video has one entry point, `src/build.py`, that builds the `.blend` from an empty file. No hand state, no edits that live only in a saved `.blend`. Fixed random seeds everywhere. Prefer the data API (`bpy.data`, `bmesh`, the evaluated depsgraph) over `bpy.ops`; when an operator is unavoidable, use `bpy.context.temp_override`. Real-world units, 1 unit = 1 metre, unless the brief says otherwise. Apply scale on anything that enters a simulation.

**Simulations are baked before rendering.** Bake every sim to a disk cache or to keyframes, check the cache covers the whole frame range, then render. Never render frames out of order against a live sim.

**Every Blender call goes through the wrappers.** `tools/run_blender.sh` for builds, bakes and checks; `tools/rq.py` for anything that renders. They add `-b --factory-startup --python-exit-code 1`, a timeout, a log file and a ledger line. Renders write image sequences with overwrite off, so a crashed chunk resumes where it stopped. Run long jobs as background shell jobs and poll their log with short commands; never hold one tool call for more than nine minutes.

**State lives on disk.** Any agent can be restarted at any moment. Before acting, read your video's `status.json`, the latest `verdict.json` and `breakdown/build-log.md`. After acting, update them. Keep replies to your parent under 150 words and point to files.

**One commit per round.** `git commit` the video's `src/` at each submission. If a round's lowest score drops, revert to the last better commit before trying something else.

**Report honestly.** A video that did not pass is labelled BEST_EFFORT with its open defects. Numbers in notes come from logs and scene stats, never from memory. A check that was skipped is listed as skipped.

**Models.** Directors, specialists and reviewers run on this session's model. Only pure bookkeeping helpers (log parsing, file counts) may use a smaller one.

## 3. Phase 0: preflight (main session, target 20 minutes)

Do these in order and write results to `state/env.json` and `logs/orchestrator.log`.

1. Record the start time in `state/run.json`. Start `caffeinate -dims` in the background on macOS and record its PID so Phase 4 can stop it. Note whether the machine is on AC power (`pmset -g batt`).
2. Find Blender: `$BLENDER`, `which blender`, `/Applications/Blender.app/Contents/MacOS/Blender`, then `mdfind`. Use the newest build found. Minimum 4.2, preferred 5.2 LTS or newer. If none: `brew install --cask blender`; if Homebrew is missing, download the official build from blender.org into `tools/blender/`.
3. Find `ffmpeg` and `ffprobe`; if missing, `brew install ffmpeg`. If that fails, encoding falls back to Blender's own FFmpeg output, and you note it.
4. Probe Blender with `tools/probe.py`: version and build hash; the render engine enum (record the exact EEVEE and Cycles identifiers); Cycles compute devices in the order METAL, OPTIX, CUDA, HIP, ONEAPI, then CPU; available denoisers; whether the Python bundled with Blender imports `numpy`.
5. Smoke renders at 320x180, one frame each: Cycles on GPU, Cycles on CPU, EEVEE headless, Workbench. Record pass or fail and seconds. Then one 960x540 benchmark frame of a fixed test scene (glossy spheres, one area light, a volume cube) on Cycles GPU at 64 samples and on EEVEE, and store both timings as the machine's speed factors.
6. Record CPU, RAM, GPU and free disk. Set the fallback mode:
   - **GPU mode** (Cycles GPU and EEVEE both work): everything as written.
   - **CPU mode** (Cycles GPU fails): finals at 1280x720, Cycles max samples halved, directors prefer EEVEE where the brief allows it.
   - **Cycles-only mode** (EEVEE headless fails): EEVEE briefs move to Cycles at 64 samples and the 60 fps video drops to 30 fps.
   - **EEVEE-only mode** (Cycles fails entirely): all briefs use EEVEE with ray tracing; photoreal targets are graded against "best possible in EEVEE" and that is stated in the report.
7. Create the folder layout in section 4 and `git init`.
8. Write the shared tools in section 5. QC tools run inside Blender's bundled Python (it ships with numpy) so nothing needs pip. Use system Python with Pillow or OpenCV only if already installed.
9. **Test the tests.** Build a synthetic 48-frame sequence and scene with planted faults: one black frame, one frame 6% brighter (flicker), a magenta patch, a duplicated frame, a missing frame, a firefly cluster, two intersecting cubes, a camera that passes through a wall, an object below the ground. `qc.py` and `scene_checks.py` must flag every planted fault and must pass a clean copy. Fix the tools until both are true.
10. **Pipeline pilot.** Build a two-second "cube falls on a plane, camera orbits" shot and take it through everything: build, bake, `rq.py` render at REVIEW_RES, `qc.py`, `sample.py`, one reviewer agent reading the frames, `encode.sh`. It must finish in under ten minutes. This is where path, permission and context problems surface, before ten teams hit them at once.
11. Write `state/plan.json`: per video, the frame count, engine, budgets, and the per-frame second caps that follow from the budgets (`FINAL_MIN_PER_VIDEO * 60 / frames`).

**Hard stops (the only ones):** no working Blender after the install attempts; no render engine passes the smoke test; less than 15 GB free disk. Write the reason at the top of `REPORT.md`, stop `caffeinate`, and end.

## 4. Folder layout

```
blender-showcase/
  REPORT.md  STATUS.md  DECISIONS.md
  state/     run.json  env.json  plan.json  board.json  final-queue.json
  tools/     probe.py  run_blender.sh  rq.py  budget.py  qc.py  scene_checks.py  sample.py  encode.sh
  lib/       showcase.py        # shared bpy helpers: device setup, render profiles, seeds, clay and wire overrides
  assets/    LICENSES.md  hdri/  tex/
  logs/      orchestrator.log  render-ledger.jsonl  blender/<job-id>.log  agents/
  videos/vNN-slug/
    brief.md                    # this video's section of this prompt, plus the director's additions
    status.json                 # gate, round, scores, budgets used, state: WORKING | PASS | BEST_EFFORT | FAILED
    plan/      shotlist.json  look.md  risks.md  events.json
    src/       build.py  shots/  checks.py
    blend/     cache/
    renders/rNN-gateX/  frames/  sheet.jpg  crops/  triplets/  qc.json  qc-specific.json  review-cut.mp4
    review/rNN-gateX/   review-A.json  review-B.json  viewer.md  verdict.json  response.md
    breakdown/ breakdown.md  build-log.md  passes/  before-after/
    final/     vNN-slug_1080p.mp4  vNN-slug_prores.mov  vNN-slug_review_540p.mp4  poster.png
  final/     copies of every deliverable, index.html, showreel-rough.mp4
```

`STATUS.md` is the live board: one row per video with gate, round, lowest score, open blockers, render minutes used, state. Update it every time a verdict lands.

## 5. Shared tools (you write and test these in Phase 0)

- **`run_blender.sh <video> <script.py> [args]`**: runs Blender headless with the safe flags, a timeout (default 20 minutes, bakes SIM_BAKE_CAP_MINUTES), stdout and stderr to `logs/blender/`, non-zero exit on Python errors.
- **`rq.py`**: the render queue. One heavy slot and one light lane, taken with an atomic `mkdir` lock that stores the PID, with stale-lock cleanup when the PID is dead. Priority order: gate E, D, C, B. It splits frame ranges into chunks no longer than CHUNK_MAX_MINUTES using the measured seconds per frame, appends `{video, gate, round, frames, seconds, engine}` to `render-ledger.jsonl`, and exits with code 75 when the video's preview or final budget is spent or the wall clock is in landing mode for that kind of job.
- **`budget.py`**: prints wall-clock time left, each video's minutes used and left, total agent spawns, free disk. Every director calls it at the start of every round.
- **`lib/showcase.py`** render profiles, applied by name so nobody hand-sets quality:
  - `ANIMATIC`: Workbench or EEVEE clay override, 640x360, every frame, no motion blur.
  - `LOOK`: FINAL_RES stills at final settings.
  - `REVIEW`: REVIEW_RES, every frame, final lighting and materials, motion blur on. Cycles at half the final sample cap; EEVEE at 32 samples.
  - `FINAL`: FINAL_RES. Cycles: adaptive sampling, noise threshold 0.02, max 256 samples unless the brief says otherwise, min 32, OpenImageDenoise with albedo and normal guides, light paths 8 total (diffuse 3, glossy 4, transmission 8, volume 1), indirect clamp 10, caustics off unless the brief needs them, persistent data on, motion blur on, shutter 0.5. EEVEE: 64 samples, ray tracing on, soft shadows, motion blur on with at least 16 steps. Both: AgX view transform, 16-bit PNG (8-bit with dither if disk is short).
  - `CLAY`, `WIRE`, `WITNESS`: cheap breakdown passes (grey override material, wireframe over clay, and a second camera that watches the hero camera move through the set).
- **`qc.py <frames dir> <shotlist.json>`** writes `qc.json`. Cuts listed in the shot list are excluded from temporal tests. Checks and fail limits:
  1. Integrity: frame count equals the plan, no missing, zero-byte or byte-identical neighbour frames, resolution and frame rate as planned.
  2. Black or white frames: mean luma under 2% or over 98% outside planned fades.
  3. Clipping: more than 5% of pixels at channel maximum in any frame (warn above 1.5%), except frames the brief exempts.
  4. Flicker: per-frame mean luma, minus its 5-frame median. A residual over 1.5% of full range is a hit; fail if more than 1% of frames are hits.
  5. Pops: SSIM between neighbours falling more than 3 sigma under its rolling median flags the frame for human eyes (sim resets, teleports, texture swaps).
  6. Fireflies: pixels more than 4 sigma over their 5x5 local median that are absent in both neighbour frames; fail above 5 per frame on more than 2% of frames.
  7. Missing textures: more than 0.05% saturated magenta pixels.
  8. Seed variance (Cycles only, run at gate C and gate E): render one hero frame with three seeds; the per-pixel standard deviation must be under 1.5 of 255 on 95% of pixels. Above that, the denoiser will boil in motion; the fix is more samples or better light sampling, never a stronger denoiser.
- **`scene_checks.py <blend> <shotlist.json>`** runs inside Blender and writes into `qc.json`:
  1. Interpenetration: `BVHTree.overlap` on evaluated meshes for every collision pair the brief declares, at every 4th frame plus every declared contact frame. Fail above the brief's tolerance (default 0.5% of the smaller object's size).
  2. Nothing below the declared ground surface.
  3. Camera clearance: the camera's distance to every mesh, tested at four sub-frame steps, stays above the larger of twice the near clip and the brief's margin.
  4. Camera kinematics: position is smooth (no velocity or acceleration jump above the brief's limit between frames outside declared whip pans and cuts), no single-frame reversals.
  5. Motion blur sanity: if any hero object moves more than 3% of frame width per frame on screen, motion blur must be on with shutter at least 0.25.
  6. Simulation caches exist and cover the full range; rigid bodies have applied scale.
  7. Render settings equal the named profile; every object has a material; frame rate, resolution and frame range equal the plan.
  8. Instancing stability: instance counts and transforms are identical between frames wherever the brief says the set is static (catches per-frame reseeding).
- **`sample.py`** builds the review packet. You run it, not the director, with a seed you choose per round:
  - `sheet.jpg`: a contact sheet of 24 to 36 evenly spaced frames, frame numbers burned in, at most 2000 px wide.
  - Full frames: first, last, each shot's midpoint, both sides of every cut, the three frames with the largest inter-frame difference, and six seeded random frames.
  - `triplets/`: three consecutive frames at four places, for flicker and boiling.
  - `crops/`: native-resolution crops no larger than 768 px (the hero, a shadow area, a frame edge, a fine-detail area) from five frames. Image readers may downscale large images, so crops are how reviewers see real pixels.
  - Before and after pairs for every frame named in the previous round's defects.
- **`encode.sh`**: PNG sequence to H.264 MP4 (`-crf 14 -preset slow -pix_fmt yuv420p`, bt709 tags, faststart) and, for finals, a ProRes 422 HQ master. Then `ffprobe` confirms frame count, frame rate and duration.

Each director's team also writes `src/checks.py` for the video-specific checks in its brief, producing `qc-specific.json`. Reviewer A reads `checks.py` and fails any check that cannot fail.

## 6. The gates

Every video passes the same five gates. Each gate has a packet, a review and a round limit.

| Gate | What is submitted | Who reviews | What it settles |
|---|---|---|---|
| A. Plan | `shotlist.json` (shots, frame ranges, lens, move, events), `look.md` (palette, references described in words, material list, light plot), `risks.md` with the descope ladder | You alone, one round | The plan matches the brief and fits the budget |
| B. Animatic | Full-length ANIMATIC render with final cameras, timing and proxy sims, plus `scene_checks` | Reviewer A and the cold viewer | Timing, camera, composition, readability, physics plausibility, clearances |
| C. Look frames | Three to five hero stills on the LOOK profile, 100% crops, the seed-variance test, measured seconds per frame, and a fit calculation against the final budget | Reviewers A and B | Realism, lighting, materials, noise; proof the final fits the budget |
| D. Review cut | Full-length REVIEW render, all automated checks, the full packet | Reviewers A, B and the cold viewer | Everything. Passing gate D makes a shippable review cut |
| E. Final | Full-length FINAL render, all automated checks, the full packet | Reviewers A and B, one fix round only | Nothing regressed at full resolution |

Gates B and C run in parallel inside a team. A fix round re-renders only the frames the fix touches. If the fit calculation at gate C says the final does not fit, the director lowers samples, simplifies the scene or shortens the piece (never below 8 seconds) until it does, and shows the numbers.

## 7. The review loop

**Who you spawn each round.** Fresh agents every round, so nobody grows fond of the work. They get the packet, the brief and the rubric. They do not get the director's notes, the build log or the last round's scores, only the last round's defect list so they can verify fixes.

- **Reviewer A, the technical supervisor.** Hunts artifacts frame by frame: noise, fireflies, flicker, boiling, aliasing, banding, clipping, denoiser smear, z-fighting, interpenetration, floating or sliding contact, popping, motion blur errors, wrong scale, sim glitches. Reads `qc.json`, `qc-specific.json` and `src/checks.py`.
- **Reviewer B, the cinematographer.** Judges whether it looks real or looks intended: light motivation and ratios, material response, composition, lens choice, focus, camera motivation and smoothness, timing and weight of motion, edit rhythm, and whether the promised "wow" beat lands.
- **The cold viewer.** Gets only the frames in order, no brief. Writes what they think they are watching, what happens in order, what looks fake and where their eye went. For photoreal briefs they answer "photo or CG?" on three hero frames.

**How reviewers must grade.** As a skeptical VFX supervisor deciding whether this goes on a studio reel. Start every criterion at 3. A 4 or 5 has to be earned with evidence: frame numbers checked and what was looked for and not found. Every defect names frames and a region. A review with no defects is rejected and redone unless each criterion lists at least four frames examined.

**The rubric, eight scores from 1 to 5.** 5: studio quality, nothing to fix. 4: strong, flaws visible only on pause. 3: clear tells at normal playback. 2: distracting defects. 1: broken.

1. Brief fidelity: every shot and beat in the brief is present and the "wow" beat lands.
2. Look target: photoreal briefs pass as footage at a glance and hold at 100% crop; stylized briefs have one coherent art direction.
3. Lighting and color: motivated sources, readable shapes, controlled contrast, no flat or blown areas.
4. Materials and surface detail: roughness variation, bevels, wear, correct scale of detail; nothing reads as default plastic.
5. Motion and physics: weight, timing, easing, contact; sims behave like the real thing.
6. Camera and composition: motivated moves, framing, focus, speed that reads.
7. Technical cleanliness: none of Reviewer A's artifact classes at normal playback.
8. Wow and rewatch: a first-time viewer wants to see it again, and at least one frame could be the poster.

**Defects** are written as `{id, severity: blocker | major | minor, frames, region, what, likely_cause, suggested_fix}`. Blocker: visible at normal speed or breaks a rule in section 2. Major: visible on a second viewing. Minor: visible on pause.

**Your verdict (`verdict.json`).** For each criterion take the lower of A's and B's scores. If they differ by 2 or more, look at the cited frames yourself and decide, with one line of reasoning. Merge duplicate defects, rank them, and keep at most MAX_FIXES_PER_ROUND, all blockers first. You also look at the contact sheet yourself at gates D and E.

**Pass rule for gates C, D and E.** All of: every criterion at least 4; no open blocker or major; all automated checks green, or waived by you with a written reason (at most two waivers per video, never for integrity, interpenetration or flicker); the cold viewer's account matches the brief's beats; every video-specific check in the brief is green. Gate B passes on criteria 1, 5 and 6 at least 4 plus green scene checks.

**The director's reply (`response.md`).** Every defect gets one of: fixed (what changed, which frames to recheck), disputed (with evidence, you rule on it), deferred (minors only). Fix only what the defects call for; no unrequested redesigns between rounds.

**When the loop stops.** The first that applies:

1. **PASS**: gate E passed. Or gate D passed and the final budget or wall clock cannot cover gate E: the review cut ships and the final goes to `state/final-queue.json`.
2. **Round limit**: MAX_ROUNDS_PER_GATE at one gate or MAX_REVIEW_ROUNDS_PER_VIDEO in total.
3. **Plateau**: two rounds in a row at the same gate where the lowest score did not rise and the count of blockers plus majors did not fall. The director takes the next step on the brief's descope ladder (that counts as a round). If the ladder is used up, stop.
4. **Budget**: `rq.py` returns 75 for this video.
5. **Wall clock**: landing mode (below).

On 2 to 5 the video ships as **BEST_EFFORT**: the highest-scoring round's cut is encoded, with scores and open defects in `status.json` and the report. A video with nothing renderable is **FAILED** with the reason.

**Always shippable.** After every gate D or E round, encode that round's cut to `final/` if its lowest score beats the cut already there. A crash or timeout at any moment still leaves the best cut on disk.

**Landing mode.** At 90 minutes before the cap: no new look experiments and no new sims; `rq.py` accepts only gate D fix chunks and gate E finals, most-ready video first. At 20 minutes before the cap: stop renders, encode what exists, go to Phase 4. Time spent paused on a usage-limit reset does not count against the cap; record it in the log.

## 8. How each director runs its team

One director per video (layer 1). Each may run up to FLEET_MAX_CONCURRENT specialists at once (layer 2), and a specialist may use a single-purpose helper (layer 3) for a narrow search or check. Nothing goes deeper. If an agent finds it cannot spawn agents, it does the roles itself in sequence and keeps each role's notes separate.

Suggested roles; merge them when a video is simple:

- **Layout and camera**: blocking, the master timeline, camera rigs, the animatic.
- **Modeling and environment**: procedural geometry, scattering, level of detail.
- **Look development**: materials, lighting, render settings, the gate C stills.
- **Effects and simulation**: rigid bodies, particles, volumes, bakes, sim checks.
- **Animation**: characters, vehicles, mechanisms, time-warps.
- **Render wrangler**: profiles, chunking, `rq.py`, benchmarks, encodes, disk.
- **Internal critic**: runs the same rubric on the packet before every submission, so the team does not waste an outside round on something it could have seen.
- **Breakdown writer**: keeps `build-log.md` current and writes `breakdown.md` at the end.

Each director starts by copying its brief into `brief.md`, calling `budget.py`, and writing gate A. Specialists own separate files under `src/` so parallel edits do not collide; `build.py` imports them.

## 9. The breakdown: each video explains itself

Every video ships with notes that let a narrator explain what the model did. These are raw notes, not a finished script.

- **`build-log.md`**, written as the work happens: each decision, each failure, each fix, with round numbers and frame numbers. Include the things that went wrong; they are the interesting part.
- **`before-after/`**: for the three most instructive defects, the same frame before and after the fix, side by side.
- **`passes/`**: CLAY, WIRE and WITNESS renders of the full piece at 640x360, plus a light-by-light still set (each light alone, then all).
- **`breakdown.md`**, 60 to 90 seconds when read aloud, first person, plain words, no hype: what I was asked to make; how I planned it; the hardest problem; what the reviewers caught and how I fixed it; the numbers (objects, polygons, simulated bodies, lights, samples, seconds per frame, rounds, render minutes). Every number is read from `qc.json`, the ledger or scene stats. Then a shot-by-shot table: frames, what is on screen, one sentence on how it was made.

## 10. Phase 4: wrap-up (main session)

1. Encode every deliverable; `ffprobe` each one.
2. Write `REPORT.md`: a table of the ten videos (state, final scores per criterion, rounds used, render minutes, open defects, file paths), the fallback mode used, every waiver, every descope step taken, what is in `final-queue.json`, and total wall-clock and agent counts.
3. Build `final/index.html`: a plain local page with each video, its poster, scores and breakdown link.
4. Build `final/showreel-rough.mp4`: the best 6 to 8 seconds of each shipped video, hard cuts, no text, converted to 24 fps 1080p.
5. Delete REVIEW and ANIMATIC frame folders of finished videos (keep the packets). Stop `caffeinate`. Confirm no Blender process is still running.
6. End with a ten-line summary in the session: one line per video with its state and lowest score.

---

# The ten briefs

Each brief gives the target. Directors may improve on it; they may not drop a named beat without using the descope ladder. Frame numbers are targets; the shot list in gate A fixes them. "Specific checks" are added to the automated checks and must be implemented in `src/checks.py` where a number is given.

## V01 `v01-night-desk`: photoreal macro

**Target.** 14 s, 24 fps, 336 frames, Cycles, one unbroken shot. A viewer should take the hero frames for photographs.

**Scene.** A maker's desk at two in the morning. Worn oak desktop with grain, fine scratches and one coffee ring. A brass desk lamp, the only warm light. An open notebook with soft pencil sketch strokes (shapes only, no readable words) and a pencil with a sharpened, slightly uneven tip. A ceramic mug with steam. A soldering iron on its stand with a thin wisp of smoke. A small 3D-printed gear with visible 0.2 mm layer lines. A glass jar of steel screws. Dust on flat surfaces and dust motes in the lamp beam. Real sizes within 10%: mug 9.5 cm tall, pencil 17.5 cm, jar 11 cm.

**Shots (one continuous motion-control move).**
- f1 to 120: 100 mm macro, f/2.8, camera 6 cm above the desk sliding 12 cm right to left across the notebook to the gear. Rack focus from the pencil tip to the gear between f60 and f100.
- f121 to 240: slow push with a 15 degree arc around the mug; steam backlit by the lamp; focus on the rim.
- f241 to 336: pull back and crane up 30 cm while the lens eases from 100 mm to 35 mm, revealing the whole desk in a pool of lamp light and blind-slat moonlight on the wall.

**Light and materials.** Key: lamp at 2700 K, a real bulb inside the shade so the shade's inner surface glows. Fill: cool 6500 K moonlight through blinds, about three stops under the key, throwing stripes. Key to fill about 8:1; darkest unoccluded areas stay above 2% luma. Wood: roughness 0.35 to 0.6 with variation, scratch normal detail. Brass: roughness near 0.25 with fingerprint smudges in the roughness and wear on edges. Glaze: coat layer with slight orange-peel bump and speckle. Paper: thin translucency and fibre bump; graphite a little glossy at grazing angles. Printed plastic: layer-line bump and a soft sheen. Glass: IOR 1.5, real wall thickness, slight absorption, dust. Every edge bevelled, minimum 0.3 mm.

**Motion and sims.** No fluid sim. Steam and smoke are animated volumes (noise advected upward at about 3 cm per second, curling, fading by 12 cm). About 2,000 dust motes drift slowly inside the lamp cone, with a faint volume there only.

**Render.** FINAL profile with max 384 samples, noise threshold 0.015, transmission bounces 12, real depth of field from a 36 mm sensor, nine aperture blades. No bloom or lens effects beyond a faint glare on the bulb.

**Specific checks.**
- Photo test: the cold viewer answers "photo" or "not sure" on at least 2 of 3 hero frames.
- Focus: at f60 and f100 the declared focus target has the highest local sharpness in frame (Laplacian variance in its box at least 1.5 times the frame median).
- Scale table: listed objects within 10% of real size.
- Bevel audit: under 5% of edges sharper than 30 degrees lack a bevel.
- Seed variance on a shadow-heavy frame passes.
- Steam reads as steam in the triplets: continuous motion, no blob, no popping.

**Descope ladder.** Drop the smoke wisp; drop the jar; shorten to 10 s; keep only the first and last moves.

**Breakdown beat.** The light-by-light set, and depth of field off against on.

## V02 `v02-canyon-sprint`: high-speed racing

**Target.** 16 s, 24 fps, 384 frames, six shots cut from one continuous master animation. Default engine Cycles (motion blur hides noise well); the director renders one hero frame in both engines at gate C and records the choice. The viewer should feel about 280 km/h.

**Scene.** Two original single-seat electric prototype racers with closed canopies and covered wheel arches, no real make, no logos, race numbers 07 and 12 only. One matte teal, one burnt orange, both with exposed carbon sections. A two-lane desert canyon road at golden hour, sun 8 degrees above the horizon. Red rock walls with layered strata, painted edge lines, old skid marks, sand on the shoulders, scattered scrub, distant mesas in haze. The road is about 1.1 km of curve: a 400 m straight, a fast left kink, a braking zone, a 90 degree right hairpin, a short chute.

**Motion.** Both cars follow the road from a speed profile: 280 km/h on the straight, 140 km/h at the hairpin apex, braking no harder than 3 g, cornering no harder than 3 g, acceleration no harder than 1.2 g. Body roll up to 1.5 degrees, pitch under braking up to 1 degree, suspension heave of about 8 mm, front wheels steered from path curvature. Wheel rotation is driven by distance travelled. Story beat: 12 drafts 6 m behind 07, puts two wheels on the sand at the kink (dust plume), then out-brakes 07 on the inside of the hairpin and leads out.

**Shots.**
1. f1 to 72: 400 mm lens at the end of the straight. The cars grow out of heat shimmer, the camera pans with them and whips off as they pass.
2. f73 to 132: chase camera 0.25 m above the asphalt, 18 mm, 3 m behind car 12, with speed-scaled shake.
3. f133 to 192: a camera rigidly mounted in car 07's rear wheel arch looking back at car 12 filling the frame.
4. f193 to 288: helicopter-style aerial, 85 mm, smooth orbit 40 m up as both brake into the hairpin; brake discs glow; 12 dives inside.
5. f289 to 336: ground camera at the inside kerb, 24 mm; cars pass within 0.5 m; the dust burst reaches the lens; one sharp shake.
6. f337 to 384: drone pull-away rising as 12 leads toward the sun, long shadows.

**Effects.** Dust from wheels on sand: particles plus volume or lit sprites, building over at least four frames, hanging and drifting after the cars are gone, rim-lit by the low sun. Subtle heat distortion on shot 1 only. Brake glow as an emission ramp tied to deceleration.

**Render.** FINAL profile, shutter 0.5. At 280 km/h a car moves 3.24 m per frame, so the road surface must streak and the wheels (about 1.5 turns per frame) must read as blurred discs.

**Specific checks.**
- Wheel roll: wheel angular speed times radius equals ground speed within 3% on every frame.
- Tyre contact: gap or penetration between each tyre and the road within 5 mm at every 4th frame.
- The cars never come closer than 0.15 m to each other or to the rock.
- Acceleration limits above hold on every frame; speed is continuous across cuts because all cameras film one master timeline.
- Camera shake under 1.5% of frame width RMS; horizon steady in shots 4 and 6.
- Screen direction is consistent between neighbouring shots except the deliberate reverse in shot 3.
- Wheels show rotational blur, never frozen spokes or a backward-turning illusion.
- The cold viewer describes the pass correctly and calls the speed very fast.

**Descope ladder.** Simplify car interiors; drop shot 3; drop heat distortion; switch to EEVEE.

**Breakdown beat.** The speed profile graph next to the footage, and the wheel-roll check catching a sliding wheel.

## V03 `v03-one-second`: extreme slow motion

**Target.** 15 s, 24 fps, 360 frames, Cycles. About one second of real time, filmed as if by a high-speed camera, with a frozen-time orbit.

**Scene.** A black studio. A tower of five fine porcelain cups and saucers on a polished black acrylic floor, each saucer with a thin gold rim line. A 40 mm steel ball falls from 0.45 m above the top cup and punches down through the tower.

**Time design.** Bake the rigid-body simulation at 2,000 steps per second for one real second, convert it to keyframes, then drive everything from one smooth time-warp curve (output frame to real time). With the warp applied in scene time, a constant shutter of 0.5 gives physically right blur at every speed: long while falling, nearly none at 2,000 frames per second.
- f1 to 60: the ball falls, real time 0 to 0.29 s (about 200 frames per second equivalent).
- f61 to 276: impact and shatter, real time 0.29 to 0.40 s (about 2,000 frames per second equivalent).
- f277 to 324: near-frozen time, real time advancing 2 ms in all, while the camera sweeps a 120 degree arc around the suspended shards.
- f325 to 360: time ramps back to real speed and the wreck collapses.

**Fracture and effects.** Each cup and saucer is pre-fractured into 150 to 400 closed, solid shards, finer near the impact path, at least 600 shards in total. Shards are held by breakable constraints so cracks spread from the impact instead of everything letting go at once. Fracture faces show matte unglazed porcelain; outer faces keep the glaze. About 3,000 chips and a faint dust puff are released from the seams at the moment each piece breaks.

**Camera and light.** 100 mm macro, f/4. A slow 5 degree drift until f276, then the orbit with focus following the largest shard. A hard, small key from high left for crisp highlights. A strong backlight from behind right so every edge, chip and dust grain is rim-lit and thin porcelain edges glow a little. Background near black (2% albedo). Reflections in the floor.

**Render.** FINAL profile, max 256 samples, glossy bounces 6, subsurface on the porcelain.

**Specific checks.**
- Before impact the cups show no fracture seams: a clay render of f10 matches the unfractured meshes at SSIM 0.995 or more.
- No shard pair interpenetrates by more than 0.3 mm on 12 sampled frames.
- No shard ever moves faster than 1.5 times the ball's impact speed; the ball keeps going down and never rebounds above 10% of its drop height.
- The time-warp curve has a continuous slope (no speed pops in the pop detector).
- During the frozen orbit the shards still drift at least one pixel, so it does not read as a still.
- Every shard is a closed mesh with thickness; no chip passes through the floor.
- At least 600 shards exist at f300.

**Descope ladder.** Three cups; one cup and saucer; drop the dust; shorten the orbit to 60 degrees.

**Breakdown beat.** The time-warp curve itself, and the fracture pattern shown in the WIRE pass.

## V04 `v04-inward`: infinite zoom loop

**Target.** 20 s, 24 fps, 480 frames, Cycles at max 128 samples, a perfect loop. The camera falls inward through five worlds at a constant rate and arrives where it began.

**Levels (each 96 frames and 250 times magnification).**
1. A planet from orbit, about 10,000 km across the frame: oceans, continents, cloud layer, thin atmosphere at the limb, city lights at the day-night line.
2. A coastline with a river delta and a city grid at dusk, about 40 km across.
3. One building's rooftop and a single lit window, about 160 m across.
4. Inside the window: a desk with a glass terrarium, about 64 cm across.
5. Inside the terrarium: moss and one dew drop on a leaf, about 2.5 mm across. Inside the dew drop floats a speck that is the planet of level 1. The loop closes there.

**Technique.** Never move one camera across twelve orders of magnitude; float precision and clip range will break. Build each level as its own scene at a comfortable scale. Within a level the camera distance to its target shrinks exponentially, so the picture grows by the same factor every frame: 250^(1/96) = 1.0592. At each handoff, the incoming level's opening view is rendered and embedded as the surface detail of the outgoing level at the target point, so the picture is already continuous before a 12-frame matched dissolve. The camera rolls 72 degrees per level at a constant rate (360 degrees over the loop). Fixed 50 mm lens. Shutter 0.25 so detail survives the zoom blur.

**Specific checks.**
- Loop closure: render frame 481 as the continuation and compare it to frame 1: SSIM at least 0.97, mean absolute difference at most 2%.
- Zoom-rate constancy: the measured scale factor between consecutive frames (log-polar phase correlation) stays within 15% of 1.0592 on every pair, handoffs included.
- No luminance step at handoffs (the flicker test is not exempted there).
- Clip start to clip end ratio at most 100,000 in every level; no jitter in the triplets.
- Detail holds: on the last 12 frames of every level, the 100% crops show no blurred or stretched texture.
- The cold viewer names at least four of the five worlds.

**Descope ladder.** Four levels; three levels; the loop is kept at every step.

**Breakdown beat.** The five scenes side by side at their own scales, and the embedded-render trick at one handoff.

## V05 `v05-level-one`: an original game that does not exist

**Target.** 12 s, 60 fps, 720 frames, EEVEE. It should look like captured gameplay from a polished third-person platformer nobody has seen before.

**Scene.** A sky-island course at sunrise over a sea of cloud. The player character is a small courier robot designed here: boxy torso, two short legs, a round visor, a lantern on a flexible antenna. Put a design sheet in `look.md` and ask reviewers what it resembles. Chunky, readable shapes; at most five hues; soft gradients; glowing collectibles with bloom; depth fog.

**The run (one continuous take).** Spawn-in effect; sprint; an arcing jump that collects five glowing orbs; a bounce pad; a mid-air dash through a ring; a landing on a moving platform; a duck under a swinging hammer; arrival at a checkpoint beacon that lights up.

**Animation.** A procedural gait with planted feet on inverse kinematics; stride length tied to speed. Six frames of crouch before each jump and eight frames of squash on landing. Every jump is a true parabola under one game gravity of 25 m/s². Orbs bob and spin, and vanish with a six-frame pop and a particle burst. Standing on the moving platform, the robot moves with it.

**Camera.** A game follow camera: a critically damped spring arm behind and above, look-ahead in the direction of travel, collision avoidance, field of view widening 8 degrees during the dash, a short shake on landings.

**Interface overlay.** An orb counter 0 to 5, a running timer that matches real time, a dash icon that empties and refills, and a "CHECKPOINT" banner at the end. Render it as a separate crisp pass or draw it from `events.json`; use a font that ships with Blender. No game title.

**Render.** FINAL profile for EEVEE, motion blur light (shutter 0.25), standard view transform if AgX dulls the palette.

**Specific checks.**
- 720 unique frames; no duplicated neighbours.
- Event sync: the counter changes within one frame of each pickup in `events.json`; the timer equals frame/60.
- Foot slide: a planted foot drifts at most 1 cm per stance; feet neither float above nor sink below the ground by more than 1 cm.
- Jump arcs fit a parabola with g = 25 within 3%.
- The camera never enters geometry; the robot stays in the central 60% of the frame except during the dash.
- Overlay text at least 28 px tall with contrast at least 4.5:1, inside a 5% safe margin.
- Originality: if any reviewer confidently names an existing game or character it resembles, that is a blocker.

**Descope ladder.** Replace legs with a hovering body that banks and bobs; drop the hammer; drop the moving platform; 30 fps.

**Breakdown beat.** The spring-arm camera drawn in the WITNESS pass, and the foot-slide check before and after.

## V06 `v06-clockwork`: the impossible one-take

**Target.** 18 s, 24 fps, 432 frames, one unbroken first-person flight. Cycles at max 128 samples; EEVEE if gate C says the budget will not hold.

**Location.** An abandoned clock tower on a sea cliff at dawn, original architecture.

**The flight.** Start high outside in fog. Dive at the 3 m clock face and pass through a missing glass pane between the hands as the minute hand sweeps by. Inside the mechanism room, fly through a spoke opening of a turning 2 m gear, timed to its rotation. Duck under the pendulum at the end of its swing. Spiral twice down the weight shaft around the hanging chains. Half-roll through an arched doorway. Skim 20 cm over the floor through shafts of dusty sunlight. Leave through a broken window, drop down the cliff, level out 1 m over the waves and fly toward the rising sun, tilting up into it at the end.

**Camera.** 14 mm, speed between 6 and 18 m/s with smooth changes, banking into turns (roll follows lateral acceleration, capped at 60 degrees), shutter 0.5.

**Mechanism.** Meshing gears with correct ratios (for example 96 and 24 teeth turning 1:4 in opposite directions), an escapement that ticks once per second with a small recoil, a seconds pendulum 0.994 m long with a 2.0 s period, weights on chains. Aged brass with patina, blackened iron, oak beams, stone, dusty glass.

**Light.** Low dawn sun through louvres making light shafts (thin volume, forward scattering), cool sky fill. Outside: a fog bank, a cliff of displaced rock, an ocean surface with foam. Exposure eases between interior and exterior over at least 12 frames.

**Specific checks.**
- Clearance: the camera stays at least 8 cm from all geometry, moving parts included, tested at four sub-frame steps. Declared near misses may go down to 5 cm.
- The near clip never cuts into geometry (no see-through frames).
- Gear ratio: angular speed times tooth count matches between meshing gears within 1%; teeth do not interpenetrate on 24 sampled frames.
- Pendulum period 2.0 s within 2%.
- The path is smooth: no speed jump over 0.5 m/s between frames, turn rate under 180 degrees per second except the half-roll (under 270).
- No more than 5% of the frame clipped for more than 6 frames, except the final tilt into the sun.
- The cold viewer recounts the route in order.

**Descope ladder.** Replace the spiral with a straight drop; end at the window in fog (no ocean); fewer gears.

**Breakdown beat.** The WITNESS pass of the whole flight path through a cutaway of the tower.

## V07 `v07-night-freight`: action chase with real continuity

**Target.** 15 s, 24 fps, 360 frames, nine shots, default EEVEE with ray-traced reflections (many lights and volumes); the director may choose Cycles at gate C. A chase that reads clearly at full speed.

**Scene.** A rain-soaked container port at night. A small courier quadcopter carrying a glowing canister is hunted by three larger pursuit drones with searchlights. All drone designs original. Containers carry no company names, only invented geometric marks. Sodium-amber floodlights on masts with visible cones, cool searchlights, red beacons, wet asphalt with puddles, light fog.

**Master timeline.** Choreograph one continuous 15 s action in world space, then film it with nine cameras. Continuity is real because every shot shows the same event.
- 0 to 2 s: the courier bursts from between stacks; the pursuers drop in overhead.
- 2 to 5 s: a slalom down a 3 m wide canyon of containers at 20 m/s; a pursuer clips a corner and throws sparks.
- 5 to 8 s: the courier dives under a crane spreader as it lowers; pursuer 1 hits it and breaks apart.
- 8 to 11 s: the courier rolls on its side through a gap between stacks with 30 cm to spare each side; pursuer 2 is too wide and peels away.
- 11 to 13 s: the courier cuts power and drops beneath a catwalk; pursuer 3 overshoots into a stack of empty barrels.
- 13 to 15 s: the courier catches itself half a metre over a puddle, skims it, and climbs past the camera into the fog.

**Shots.** A wide crane-down opener (2 s); a 16 mm chase camera (1.5 s); a 50 mm reverse on the pursuers (1 s); a 135 mm side track with containers wiping the foreground (1.5 s); a low angle under the spreader (1.5 s); the impact close (1.5 s); a pursuer's point of view at the gap (1.5 s); a top-down through the gap (1.5 s); a low hero angle for the escape (3 s).

**Edit rules.** Average shot under 2 s. Cut on motion. Keep the courier's screen direction between neighbouring shots unless a head-on or point-of-view shot bridges the change. Each cut changes angle by at least 30 degrees or focal length by at least a factor of two. The subject enters each shot within 15% of frame width of where it left the last.

**Effects.** Rain as motion-blurred streaks with one direction and density everywhere; ripple rings on puddles; sparks that start at the contact point, fall under gravity, bounce once, fade within 0.4 s and light the wet ground; pursuer 1 pre-fractured into parts with a smoke puff; barrels as rigid bodies; rotors rendered as blurred discs.

**Specific checks.**
- Each shot's frames map to a contiguous stretch of the master timeline; overlaps of up to 6 frames are allowed only at the impact.
- Declared gaps keep at least 0.2 m clearance; every collision that is shown happens within one frame of the geometric contact; nothing else interpenetrates.
- Shot-length table and the cut rules above hold.
- Rain direction and density match across shots; searchlight cones land where the drones point.
- Rotors are blurred, never frozen.
- The cold viewer says who is chasing whom and how many pursuers remain after each beat.

**Descope ladder.** Two pursuers; drop the barrel beat; drop puddle ripples.

**Breakdown beat.** The top-down map of the master timeline with all nine camera positions.

## V08 `v08-chain-reaction`: five thousand dominoes and a reveal

**Target.** 16 s, 24 fps, 384 frames, Cycles at max 128 samples, real time, one continuous shot ending on a picture made of fallen dominoes.

**Scene.** A polished concrete studio floor under a large soft overhead light with a warm rim light. About 5,300 lacquered dominoes, each 48 x 24 x 7.5 mm: a 150-piece spiral lead-in, four branches of 40, a short staircase, a trigger line, and a field of 80 x 60 that falls column by column. Each field domino is dark on the face that shows while standing and coloured on the face that shows once fallen, so the fallen field forms an original 80 x 60 pixel picture of a crescent moon and stars. A steel marble rolls down a small ramp and starts it.

**Physics.** Rigid bodies with shared mesh data. Spacing 22 to 26 mm, friction 0.5 to 0.6, almost no bounce, at least 10 solver substeps. Dominoes start deactivated so only the moving front is simulated. Tune spacing and friction on a 300-piece slice first, then bake the full set inside the bake cap. The field's 80 columns are tipped in sequence by the trigger line so the whole field falls in about four seconds as a diagonal sweep.

**Camera.** 35 mm at 10 cm above the floor with shallow focus, tracking the wave front and holding it a third of the way into frame. As the field begins, crane up 8 m and tilt to straight down, arriving exactly as the last domino lands. Hold one second on the finished picture.

**Specific checks.**
- All dominoes end tilted more than 60 degrees; list any that stand.
- The front never stalls: its position along the route only increases, at 0.6 to 1.4 m/s.
- No domino moves before it is struck; none exceeds 3 m/s; none ends below the floor.
- The final top-down frame, reduced to 80 x 60, matches the target picture on at least 97% of cells.
- The wave front is in frame on at least 95% of frames before the crane-up.
- The last domino lands before the hold begins.
- Re-baking gives identical final transforms (deterministic).

**Descope ladder.** A 60 x 40 field; a 40 x 30 field; drop the staircase.

**Breakdown beat.** The 300-piece tuning tests that failed, and the target picture next to the fallen field.

## V09 `v09-one-day`: twenty-four hours in fifteen seconds

**Target.** 15 s, 24 fps, 360 frames, Cycles at max 128 samples. Each frame is four minutes of a day, from 03:00 to 03:00. A photoreal time-lapse with no flicker.

**Scene.** An alpine lake valley. Terrain from layered and ridged noise with softened slopes. A conifer forest of three or four procedural tree types, tens of thousands of instances with distance-based detail. A lake with gentle ripples. A wooden jetty and a 3.5 m rowing boat for scale. Foreground grass and rocks.

**Sky and time.** A physical sky driven by real solar geometry for latitude 46 degrees north at the equinox: sunrise near f46, noon near f136 with the sun about 44 degrees up, sunset near f226. The director computes sun elevation and azimuth per frame from the standard formulas and drives both the sky and the sun lamp from the same numbers. A star field and a faint band of galaxy rotate around the celestial pole at 15 degrees per hour and fade in only when the sun is more than 6 degrees below the horizon. Clouds are volumes or lit shells that drift and evolve continuously, building in the afternoon and clearing at dusk, with their shadows crossing the valley. Mist lies on the lake before dawn and burns off by f100.

**Camera and exposure.** A motion-control move: 6 m forward along the jetty and a 10 degree pan over the full day, eased at both ends. 24 mm, f/8. Exposure and white balance ramp smoothly from day to night, about eleven stops, so mean brightness stays between 12% and 60%. Shutter 0.5 so stars draw short trails and clouds smear slightly.

**Specific checks.**
- Flicker: the luma curve minus its 9-frame smooth stays within 1.0%; no step over 4% between neighbours.
- Sun: computed and scene sun directions agree within 0.5 degrees on every frame; azimuth only increases.
- Sky and lamp agree: shadows point away from the visible sun on sampled frames.
- Stars turn at a constant rate around one pole, are absent while the sun is above minus 6 degrees, and never draw in front of mountains or clouds.
- Tree instances are identical from frame to frame (count and transforms).
- Cloud motion has no pops; seed variance passes on one night frame.
- Horizon level within 0.2 degrees; trees 15 to 30 m; boat 3.5 m.

**Descope ladder.** Clouds as lit shells; drop the galaxy band; thin the forest; 12 s.

**Breakdown beat.** The sun-path chart against the frames, and the exposure ramp curve.

## V10 `v10-layer-peel`: the model explains its own work

**Target.** 20 s, 24 fps, 480 frames. One hero object revealed layer by layer, each layer labelled in plain words, ending in full photoreal motion. Cheap passes in Workbench or EEVEE, the final layer in Cycles at max 256 samples.

**Subject.** An original mechanical dragonfly perched on a twig: brass and steel body with fine joints, glass eyes, wings of thin film with iridescence and visible veins.

**Structure.** The camera makes one continuous 90 degree macro orbit (100 mm, f/4 once the lens stage arrives). A vertical bar of light sweeps across the frame at each change and reveals the next layer. Every layer is the same animation and the same camera, rendered as its own pass and combined with an animated mask.
1. f1 to 60, blockout: grey primitives. Label: "1 · big shapes first".
2. f61 to 120, mesh: wireframe over clay. Label: "2 · " plus the true face count, for example "84,000 faces, all code".
3. f121 to 180, rig and motion: joints shown, a wing test and a head tilt. Label: "3 · make it move".
4. f181 to 250, materials arriving part by part. Label: "4 · brass, glass, thin film".
5. f251 to 320, lights switching on one at a time. Label: "5 · " plus the true light count.
6. f321 to 380, lens: depth of field and motion blur switch on. Label: "6 · 100 mm, f/4".
7. f381 to 480, final: the wings start beating at 30 beats per second, the dragonfly lifts off, the camera follows for two seconds and it leaves frame.

**Labels.** Text in the scene with a thin leader line to the feature. Five words or fewer, one label on screen at a time, each for at least two seconds, capital height at least 4% of frame height, in the safe area. Numbers are read from the scene by script at render time. A font that ships with Blender.

**Specific checks.**
- Label truth: every number on screen equals the scene statistic it names.
- Legibility: capital height, at least 7:1 contrast against the local background, duration and safe area as above.
- Registration: in static regions, neighbouring passes line up to the pixel along the wipe; all passes use identical camera and animation.
- Wings in the final layer are blurred fans, never frozen or strobing.
- Thin film looks like insect wing, not plastic wrap; glass eyes refract; macro focus holds on the head.
- The cold viewer can retell at least five of the six build steps in their own words.

**Descope ladder.** Drop the rig layer; end perched with only the wings starting; fewer labels.

**Breakdown beat.** This video's `breakdown.md` doubles as its narration notes, one paragraph per layer.

---

# Start

Begin Phase 0 now. When the tools pass their own tests and the pilot shot is through, fan out all ten directors at gate A together; the render queue keeps the machine from being overrun. Keep `STATUS.md` current, and end with Phase 4 no matter how the night went.
