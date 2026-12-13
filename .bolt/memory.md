# Project memory

## Product intent & audience

- **NeighborNet** — a community-oriented web app for discovering and sharing local places.
- Core features already present: tabs-based navigation, search, saved places, reviews, and an emergency button.
- Single-user-friendly local discovery; intended to eventually serve multiple users with shared data.

## Brand personality & voice

- Casual, neighborly, helpful — consistent with a community/local-discovery product.

## Visual design & UX direction

- Single-page layout organized around tabs for sections (browse, saved, etc.).
- Prominent safety affordance: an emergency button is a key UI element.
- Interactive elements: search input, save/bookmark actions, review submissions.

## Decisions, constraints & rationale

- App currently exists as one self-contained page with **no build configuration** — no framework, bundler, or compile step; changes appear immediately.
- Data is currently **sample data persisted only in the browser**; listings and reviews won't sync across devices.
- Database connection is not yet set up: connection details are empty and required tables don't exist. Code has spots prepared to connect.
- Rationale for upgrade path: moving to a proper project setup with a framework and configured database is the standard next step when expanding a Bolt project.
- No authentication is implemented yet; if added, credentials must live in secure storage (never in the page or memory).

## Open questions & assumptions

- User was unfamiliar with the concept of "build configuration" — explanations should stay plain-language.
- Pending offer: set up the database so listings and reviews persist for all users (awaiting user confirmation).
- Assumed goal: multi-user, persistent data; confirm intended audience scale and whether accounts/auth are needed.