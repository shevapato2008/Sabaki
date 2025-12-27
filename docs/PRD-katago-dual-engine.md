# PRD: Dual Engine Analysis (Local GTP + Cloud HTTP) for Sabaki

## Overview
Enable Sabaki users to access fast local analysis on weak devices while also tapping cloud GPU KataGo for deeper analysis, without changing how analysis appears on the board.

## Goals
- Keep existing local GTP engine workflows intact.
- Add a cloud analysis option via KataGo request API (HTTP/WebSocket).
- Present analysis results uniformly on the board regardless of source.
- Allow users to choose or automatically route analysis between Local and Cloud.

## Non-Goals
- Replacing the existing GTP engine path.
- Building new KataGo models or training features.
- Multi-user server management or billing systems.

## Personas
- Casual player: wants quick, low-latency suggestions during play.
- Reviewer: wants deeper analysis for key positions.
- Teacher/coach: wants reliable, shareable analysis in lessons.

## User Stories
- As a player, I want fast local analysis so the UI stays responsive.
- As a reviewer, I want deeper cloud analysis for critical positions.
- As a teacher, I want to switch engines without changing my workflow.
- As a privacy-conscious user, I want to opt in before sending positions to the cloud.

## Functional Requirements
- Engine profiles: Local (GTP) and Cloud (HTTP).
- Routing policy: manual selection and optional automatic routing (fast local, deep cloud).
- Status indicators for engine availability and source (Local/Cloud).
- Analysis panel and board overlays stay consistent across sources.
- Game-play move generation can use the selected engine source.
- Fallback behavior when cloud is unavailable (use local if configured).

## UX Requirements
- Clear control to choose engine source (menu/toolbar/settings).
- Visible badge or status line showing Local vs Cloud per analysis.
- Graceful error messaging for unreachable or busy cloud engines.

## Performance and Reliability
- Local analysis should remain low-latency for interactive play.
- Cloud analysis should tolerate higher latency and provide deeper results.
- Debounce navigation requests and cache analysis per node.

## Privacy and Security
- Explicit opt-in before using cloud analysis.
- Support TLS/auth if required by the deployment.
- Avoid sending sensitive metadata beyond board state.

## Risks and Mitigations
- Increased complexity: keep a unified internal analysis model.
- User confusion: surface clear labels and defaults.
- Cloud latency: use local results immediately when available.

## Milestones (Suggested)
- Phase 1: Add engine profile UI and local/cloud selection.
- Phase 2: Integrate HTTP analysis path and normalization.
- Phase 3: Add routing policy, caching, and fallbacks.

## Open Questions
- What routing policy should decide Local vs Cloud automatically?
- How should the UI indicate Local vs Cloud across views?
