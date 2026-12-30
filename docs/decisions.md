# Decisions

Recorded on 2026-12-30 from the code and git history.

## Saved copy first
**Decision:** The service worker answers from its cache and only uses the network for files it hasn't saved.

**Why:** Not recorded. It makes the app work offline.

**Trade-off:** Updates only reach returning visitors when the service worker changes.
