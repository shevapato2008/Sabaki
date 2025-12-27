# KataGo Request API Integration Plan for Sabaki

## Goal
Use KataGo's HTTP/WebSocket request API endpoints (not GTP) to fetch structured analysis responses and render them on the Sabaki game board.

## Scope and Assumptions
- Endpoints follow `KataGo/docs/RealTimeIntegrationPlan.md`: `POST /analyze`, `WS /stream_analysis`, `GET /health`.
- Requests/Responses use the analysis JSON format (`moves`, `initialStones`, `rules`, `komi`, `moveInfos`, `rootInfo`).
- This is a planning document only; no code changes are made here.

## Dual Deployment Evaluation (Local + Cloud)
- Local KataGo on weak devices (GTP) gives low latency, offline use, and privacy.
- Cloud KataGo (HTTP) provides deeper analysis and heavy tasks on GPUs.
- Two transports increase complexity and QA effort but preserve compatibility and allow gradual rollout.
- Recommendation: keep the existing GTP path for local engines, add an HTTP path for cloud, and normalize both into one internal analysis model so the UI stays transport-agnostic. Optionally support a local HTTP gateway if present.

## Plan
1. Engine profiles and routing
   - Define engine profiles: Local-GTP (existing) and Remote-HTTP (new).
   - Add a routing policy: manual selection per task, or automatic (fast local preview, deep cloud analysis).
   - Configure per-profile limits: max visits, timeouts, concurrency.
   - For Remote-HTTP, call `GET /health` and surface status in the UI.

2. Build request payloads from the board (HTTP path)
   - Collect the current position from the game tree (root to current node) and serialize into:
     - `moves`: ordered list of played moves in KataGo format.
     - `initialStones`: handicap or setup stones from the root.
     - `rules`, `komi`, `boardSize` (consistent with Sabaki settings).
   - Generate a unique `id` per request to correlate responses.
   - For streaming, include a request option to match `reportDuringSearchEvery` semantics in the gateway.

3. Request flows
   - One-shot analysis: `POST /analyze` on demand (analysis panel open, manual refresh, or hover).
   - Live analysis: open `WS /stream_analysis` when analysis mode is enabled; send a request per position change.
   - For game-playing: select the top move from `moveInfos` (or highest visits) and commit to the board; record the engine source.
   - When the user navigates or edits the tree, cancel or supersede prior requests by issuing a new `id` and ignoring stale responses.

4. Response normalization
   - Parse the HTTP response and map:
     - `moveInfos[]` into suggestion rows (move, visits, winrate, scoreLead, PV).
     - `rootInfo` into board-level metrics (winrate/score graph or status line).
   - Convert KataGo coordinates to Sabaki board coordinates (including pass/resign markers).
   - Map local GTP analysis into the same internal shape to keep rendering code unified.

5. Board and UI integration
   - Overlay top-N `moveInfos` as markers on the board with winrate/score annotations.
   - Render PV lines on the board or in the analysis panel using Sabaki's existing PV display.
   - Show the active engine source (Local or Cloud) in analysis UI.
   - Optionally render fast local results immediately, then replace with deep cloud results when ready.

6. Reliability, fallback, and privacy
   - Debounce rapid navigation to avoid flooding the API.
   - Apply timeouts and surface "engine busy" or "unreachable" states gracefully.
   - Cache the latest analysis per node to avoid redundant requests when revisiting positions.
   - If remote fails, fall back to local; if local is unavailable, allow remote-only mode.
   - Require explicit opt-in for remote analysis and support TLS/auth if needed.

7. Validation checklist
   - Verify coordinate mapping on a known position from `RealTimeAPI_TestGuide.md`.
   - Confirm switching between Local and Remote preserves analysis UI and node association.
   - Ensure stale responses are ignored after fast navigation and fallbacks behave as expected.

## To-Do Questions
- What concrete routing policy should pick Local vs Cloud (e.g., visits thresholds, analysis modes)?
- How should the UI indicate Local vs Cloud (badge, status line, tooltip)?
