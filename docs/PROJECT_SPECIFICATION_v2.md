# System Architecture

Our pipeline is a straight line of data: **Pre-recorded Clip → Detector → Incident Timeline → Context Engine → Gemma → Digital Incident Record (Decision Card) → Operator UI → Audit Log**. No live cameras or training loops needed — everything works on pre-captured clips in a Kaggle notebook.

1. **Frame Sampling & Detector:** We begin with a short CCTV clip (simulated file input). We sample 3–5 key frames (e.g. start, middle, end). Each frame is run through a lightweight detector (e.g., a person/motion model like YOLOv8 Nano or MediaPipe pose). This detector is deliberately simple and **only tags** things (person, motion, door open, etc.); it does *not* make decisions. Its output is a list of event tags with timestamps.

2. **Incident Timeline Builder:** We convert the detector's tagged events into a timestamped sequence (e.g. "00:05 – Person enters; 00:07 – Door opens; 00:10 – Person exits"). This timeline string is one of Gemma's inputs. It provides Gemma with the temporal context of the alert, so Gemma can reason over the *sequence* of actions, not just a static snapshot.

3. **Context Engine (Security Profiles):** We maintain a small JSON profile for each camera/environment. For example, a "Warehouse" profile might list operating hours (08:00–17:00), restricted zones (storage area), and expected objects (forklift, employee). At runtime, we load the relevant profile and any recent stats (e.g. false alerts count). This context is fed to Gemma as well.

4. **Gemma 4 Reasoning Engine:** Now we call Gemma via our abstracted interface (see Technology Stack below — this abstraction is what lets us switch between the Kaggle-provided model and the Gemma API without touching downstream code). We give it: one or more frames' images, the event timeline, and the context profile text. We prompt Gemma to produce a **Decision Card** in JSON. The prompt instructs Gemma to combine visual cues and context, and to output a JSON object with fields like `decision`, `confidence`, `reason`, `evidence`, `context_used`. We enforce a strict schema so parsing is reliable. If Gemma is unsure, it will output a call to `get_more_frames()`, and we will feed it additional frames in a second call. This native function-calling ensures Gemma requests data rather than hallucinates.

5. **Digital Incident Record (Decision Card):** The JSON from Gemma is our **Digital Incident Record (DIR)** for that alert. It includes:
   - `decision`: ESCALATE / IGNORE / UNCERTAIN
   - `confidence`: a human-readable measure (e.g. HIGH, MEDIUM, or numeric)
   - `reason`: Gemma's textual justification
   - `evidence`: list of visual/text cues used
   - `context_used`: the profile or situational context lines considered
   - `operator_action`: initially "Pending Review"
   - `audit_hash`: filled in during the audit step
   - (optionally) `sitreps`: auto-generated report text (for escalated cases)

   This DIR is the **single source of truth**. The operator UI renders it, the audit logger appends it, and any SITREP or history viewer reads from it. No fragmented state — all pieces of the project view the same structured data.

6. **Operator Review UI:** We present the Decision Card to the human operator. They see the video frames and Gemma's reasoning. They can click "Confirm" (agree and escalate), "Ignore" (dismiss despite Gemma's suggestion), or "Request More Frames" (rerun analysis with a longer clip). The operator's choice is recorded back into the DIR (`operator_action`). This enforces our human-in-loop rule: *no autonomous alerts or dispatches*. Every escalation results from human confirmation.

7. **Hash-Chained Audit Log:** Once the operator finalizes the incident, we append the DIR to an append-only log (`audit_log.jsonl`). Each entry includes a `prev_hash` field. We compute `current_hash = SHA256(serialized_record + prev_hash)`. The first entry uses a fixed genesis hash. This chaining means any change to a past entry invalidates all subsequent hashes — a lightweight, tamper-evident mechanism (not a blockchain, and we won't call it one).

**Why this fits an 8-hour hackathon:** We use only pre-recorded clips and a simple file-based pipeline — no streaming or hardware setup. We leverage existing pretrained tools (YOLO Nano, Gemma) rather than training anything. There is exactly **one moving AI part** (Gemma) whose prompt is our "secret sauce"; everything else is deterministic glue code. Because every downstream feature reads from the same DIR object, we avoid parallel data representations and can build/test each block sequentially.

---

# Technology Stack

- **Language & Environment:** Python in a Kaggle Notebook. (If Kaggle access is unreliable, a local Colab is the fallback.) No Docker or cloud infra needed.

- **Computer Vision Detector:** A lightweight person/motion/door detector — YOLOv8 Nano (via Ultralytics/PyTorch) or MediaPipe. We only need to detect **presence** of people/motion and simple events (door open); accuracy beyond that isn't critical since Gemma does the reasoning. Frame sampling handled via OpenCV.

- **Large Model (Gemma 4) — Dual Access Path (this is the key change in this version):**
  We are **not** relying solely on a Kaggle-provided Gemma model. We will build and test **both** access paths so the team is never blocked on hackathon day:

  1. **Kaggle-Provided Model (Path A):** If Kaggle offers Gemma 4 as a Kaggle Models asset, we load it in-notebook and run inference locally — zero external calls, zero API cost, but dependent on organizer setup and available compute.

  2. **Gemma API via Google AI Studio (Path B):** We generate a free API key from Google AI Studio ahead of the hackathon. This is a genuinely free tier — no credit card required — though it is **rate-limited** (expect low requests-per-minute and a capped daily request count on free-tier Flash/Flash-Lite-class models). This matters practically: **we must not rely on rapid repeated retries during the live demo**, since we could hit the rate limit mid-presentation. We should pre-test our exact demo sequence against the free tier beforehand to confirm it stays within limits, and keep a small buffer of pre-computed/cached responses for the exact demo clips as a safety net.

  We write **one abstracted function**, e.g. `def analyze_incident(frames, timeline, context)`, which internally tries the Kaggle-local path first and falls back to the Gemma API if unavailable. Both paths return the same parsed JSON shape, so nothing downstream needs to know which path served the request. The notebook must handle the API key securely (Kaggle Secrets or a local env var — never hardcoded in the notebook).

- **Data Handling:**
  - **JSON:** All structured data (DIR, context profiles, audit log) is JSON/JSONL, handled via Python's `json` library, with manual/`jsonschema` validation of Gemma's output.
  - **Hashing:** Python's built-in `hashlib.sha256` for the audit chain.
  - **Storage:** Append-only `audit_log.jsonl`. Optionally a small in-memory list of recent incidents for the "similar incident retrieval" stretch goal.

- **UI:** A simple notebook-friendly interface — Gradio for interactive buttons and image display, or IPython widgets as a lighter fallback. Shows key frame(s), the formatted Decision Card, and Confirm/Ignore/Request-More-Frames controls. No full frontend framework — just whatever gives a clear, reliable demo.

- **Function Calling (Gemma):** We explicitly use Gemma's native function calling for `get_more_frames()` — a Python stub that returns an expanded frame list or signals a re-run. This is only wired up for the free-API path if function-calling is supported there; if the Kaggle-local path doesn't expose the same interface, we implement the same behavior manually (detect the UNCERTAIN decision, then call the function ourselves) so the user-facing behavior is identical regardless of access path.

- **Version Control:** GitHub for code; Kaggle notebooks synced with GitHub at major checkpoints.

- **Explicitly Not Doing:** No model training or fine-tuning. No face recognition, cross-camera re-identification, or numeric risk-scoring engines. If time allows and only as a bonus, simple frame-blurring for privacy — out of scope for the core demo.

- **Cost Note:** Because Path B (Gemma API) is free-tier and rate-limited rather than unlimited, our default/primary path for the actual demo should be whichever one is more reliable after pre-testing — likely the Kaggle-local model if available, with the API as a genuine working fallback rather than an untested theoretical one.

---

# Implementation Plan (Building with Antigravity)

We will use **Antigravity** as our AI coding agent to build this in the 8-hour window, working from the Kaggle notebook environment. The plan below is structured as sequenced, concrete tasks so Antigravity can execute one phase at a time, with explicit human checkpoints before moving on — this matters more than usual because two things in this project (Gemma's JSON consistency, and which access path actually works on the day) can't be verified by the agent alone; a human needs to eyeball the actual output.

## Project Structure (file layout)
- `/notebook.ipynb` — main Kaggle notebook orchestrating steps.
- `src/`
  - `detector.py` — frame sampling and detection logic.
  - `context.py` — security profile loader.
  - `prompt_engine.py` — Gemma prompt templates and the dual-path `analyze_incident()` call interface.
  - `audit.py` — hash-chain logging utilities.
  - `sitreps.py` — optional SITREP formatting.
  - `ui.py` — optional Gradio UI wrapper.
- `data/` — sample video clips/images (pre-recorded).
- `context.json` — static camera/environment profiles.
- `audit_log.jsonl` — output after running.
- `requirements.txt` — e.g. opencv-python, ultralytics, gradio, google-generativeai (or the relevant Gemma API SDK).

## Phase 1: Foundation — Schema & Parsing (~0.5h)
**Tasks:**
- Define the JSON schema for the Decision Card / Digital Incident Record. Write `validate_dir(json_obj)` to check required fields.
- Create a minimal dummy DIR manually and confirm the validator accepts it.
- Write a parser with retry logic for malformed Gemma JSON output.

**Human checkpoint:** Manually feed the validator both a valid and a deliberately broken JSON object and confirm it correctly accepts/rejects each. Do not proceed until this is solid — every later phase depends on trusting this output format.

## Phase 2: Detection & Timeline (~1h)
**Tasks:**
- Load a sample clip from `data/`, extract 3 key frames via OpenCV.
- Run YOLOv8 Nano (or MediaPipe) on each frame; collect tags (Person, Motion, DoorOpen).
- Build the Incident Timeline string from tagged, timestamped events.

**Human checkpoint:** Print the timeline for a test clip and visually confirm it reads sensibly. Confirm the builder handles a clip with zero detections without crashing.

## Phase 3: Dual-Path Gemma Access & Prompt Engineering (~1h)
**Tasks:**
- Set up `context.json` with at least two profiles (e.g. warehouse, campus).
- Write `load_context(camera_id)` in `context.py`, returning a formatted text block.
- Draft the Gemma prompt in `prompt_engine.py`, instructing strict JSON-only output matching the DIR schema.
- Implement `analyze_incident(frames, timeline, context)`:
  - Try the Kaggle-local model path first, if available.
  - Fall back to the Gemma API (Google AI Studio key, loaded securely) if the local path isn't available.
  - Both paths must return validated JSON via the Phase 1 parser.

**Human checkpoint (critical, do not skip):** Before wiring this into the rest of the system, manually test **both** paths independently against a couple of clips:
1. Confirm the Kaggle-local path actually loads and runs (or confirm it's genuinely unavailable, so you know you're on the API path for the whole event).
2. Confirm the API path works within the free-tier rate limit — run your intended demo sequence once end-to-end here specifically to check you won't hit a 429 rate-limit error live in front of judges.
3. Only after both are manually confirmed working (or confirmed which one you're committing to) should Antigravity proceed to wire this into Phase 4 onward.

## Phase 4: Decision Card & Audit Trail (~1h)
**Tasks:**
- Convert `analyze_incident` output into the full DIR object, adding `incident_id` (UUID) and `timestamp`.
- Implement the hash-chain in `audit.py`: genesis hash for the first entry, `hash = SHA256(serialized_dir + prev_hash)` for each subsequent one, appended to `audit_log.jsonl`.
- Log both ESCALATE and IGNORE decisions (Defensible Dismissal requires this).

**Human checkpoint:** After logging two-plus records, manually tamper with an earlier record's `decision` field and rerun a chain-verification function. Confirm it correctly flags the break. This proves the tamper-evidence claim before you ever say it out loud to a judge.

## Phase 5: Operator Review UI (~1.5h)
**Tasks:**
- Build a simple Gradio (or console-based) UI showing the last DIR's frames and JSON fields, with Confirm / Ignore / Request More Frames controls.
- On Confirm/Ignore: update `operator_action` in the DIR and finalize.
- On Request More Frames: fetch additional frames from the same clip, rerun `analyze_incident` with the extended timeline, cap retries at 1 to avoid loops.

**Human checkpoint:** Walk through all three operator actions manually on test incidents and confirm the DIR and audit log reflect each correctly, including cases where the operator overrides Gemma's recommendation (this is the Defensible Dismissal proof point).

## Phase 6: Strong Add-Ons — only if Phases 1–5 are stable (~1.5h)
*Attempt only after the full core pipeline demos cleanly end-to-end.*

- **SITREP Generator (0.5h):** Format an ESCALATE DIR into a readable summary (timeline + key evidence + decision).
- **Attention Budget Dashboard (0.5h):** Aggregate counts from `audit_log.jsonl` (total alerts vs. escalated vs. ignored vs. pending) into a simple summary view.
- **Similar Incident Retrieval (0.5h, if time remains):** Filter `audit_log.jsonl` by structured tags (`security_profile`, `zone`, `time_bucket`, `decision`, `event_type`) — not free-text matching, since Gemma's phrasing varies between calls.

**Human checkpoint per add-on:** Test each in isolation on one example before considering it done. Never let an add-on task block or destabilize the already-working core pipeline — if a Phase 6 change breaks something in Phase 1–5, revert immediately rather than debugging under time pressure.

## General Notes for Antigravity
- **Always validate Gemma's JSON output after every call** — never assume it parsed correctly. Log the raw output on failure so a human can inspect it.
- **Build and test each module in isolation** before wiring modules together (e.g., Phase 2 and Phase 3 can be developed independently, then connected).
- **Must-haves before nice-to-haves, always.** If the clock is tight at any point, stop advancing new features and instead re-verify Phases 1–5 are still working end-to-end. A short, flawless demo beats a long, fragile one.
- **The dual-Gemma-access decision from Phase 3 should not be revisited later.** Once the team has manually confirmed which path (or both) they're using, lock it in — don't let Antigravity silently switch paths mid-build without a human re-confirming the rate-limit/reliability check.
