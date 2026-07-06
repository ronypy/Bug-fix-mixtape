# Mixtape — Codebase Map

## Overview

Mixtape is a small Flask + SQLAlchemy REST API for a social music app: friends share songs, build collaborative playlists, rate songs, track listening streaks, and see what their friends are listening to. There is no frontend in this repo — it's a pure JSON API, backed by SQLite (`instance/mixtape.db`).

The app follows a three-layer structure:

```
routes/    → HTTP layer: parses requests, calls one service function, shapes the JSON response
services/  → business logic: DB queries, validation, side effects (notifications, streak updates)
models.py  → SQLAlchemy ORM models shared by every layer
```

## Main files

### `app.py`
Flask application factory (`create_app`). Initializes the `db` (Flask-SQLAlchemy) extension, sets config (DB URI, secret key — overridable via env vars or a `config` dict passed in, which is how tests use an in-memory SQLite DB), registers the four blueprints under their URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()` on startup. `db` is defined here and imported everywhere else (`from app import db`), so `app.py` is the root of the import graph.

### `models.py`
All SQLAlchemy models plus three raw association tables:
- **`friendships`** — self-referential many-to-many on `User` (symmetric; `seed_data.py` inserts both directions manually).
- **`song_tags`** — many-to-many between `Song` and `Tag`.
- **`playlist_entries`** — many-to-many between `Playlist` and `Song`, but with extra columns (`position`, `added_by`, `added_at`), so it's a true association table rather than a plain `secondary=` table.

Entities: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`. Every model has:
- a UUID string primary key (`default=generate_uuid`),
- a `to_dict()` method used to serialize directly into `jsonify()` responses — there are no separate serializer/schema classes.

### `routes/` — HTTP layer (one blueprint per resource)
- **`songs.py`** (`/songs`) — search, get-by-id, rate, and record-a-listen endpoints.
- **`playlists.py`** (`/playlists`) — create playlist, get playlist metadata, list songs in a playlist, add a song to a playlist.
- **`users.py`** (`/users`) — get user profile, get streak, list/read notifications.
- **`feed.py`** (`/feed`) — "friends listening now" and general activity feed.

Every route follows the same shape: pull params from `request.args`/`request.get_json()`, call exactly one service function, wrap it in `try/except ValueError` to turn domain errors into `400`/`404` JSON responses. Routes contain no query logic or business rules themselves.

### `services/` — business logic layer
- **`streak_service.py`** — `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`, which increments/resets `User.listening_streak` based on whether the last listen was today, yesterday, or longer ago. `get_streak()` reads it back.
- **`feed_service.py`** — `get_friends_listening_now()` (friends' listens in the last 24h, deduped to one per friend) and `get_activity_feed()` (most recent N events across friends, no recency filter, no dedup). Both query `ListeningEvent` directly.
- **`search_service.py`** — `search_songs()` (title/artist substring match, outer-joined with tags) and `get_song()`.
- **`notification_service.py`** — `create_notification()` (low-level insert), `add_to_playlist()` (adds a song to a playlist, then notifies the original sharer), `rate_song()` (upserts a `Rating`), plus `get_notifications()` / `mark_as_read()`.
- **`playlist_service.py`** — `create_playlist()`, `get_playlist()`, `get_user_playlists()`, and `get_playlist_songs()` (joins through `playlist_entries`, ordered by `position`).

### `seed_data.py`
Standalone script (`python seed_data.py`) that drops and recreates all tables, then inserts 5 users with friendships, 25 songs with varying tag counts, listening events at different ages (some within the last 30 minutes, some 1–14 days old — deliberately shaped to exercise the "listening now" recency boundary), streak state, 3 playlists, and one notification. It's the same `create_app()`/`db` used by the real app, just run standalone with `db.drop_all()` first.

### `tests/`
Pytest suites per service (`test_streaks.py`, `test_search.py`, `test_playlists.py`), each with its own `app` fixture using an in-memory SQLite DB (`sqlite:///:memory:`) so tests don't touch `instance/mixtape.db`. Docstrings/comments in these tests describe the exact buggy behavior they're pinned against (e.g. `test_playlist_returns_all_songs` notes "Bug causes this to return 4").

## Data flow: adding a song to a playlist → notification

This is the clearest example of a route triggering a service, which triggers a side-effecting call into a different service.

1. **`POST /playlists/<playlist_id>/songs`** (`routes/playlists.py:43`) — reads `song_id` and `added_by` from the JSON body, validates both are present, then calls `add_to_playlist(playlist_id, song_id, added_by)`.

2. **`add_to_playlist()`** (`services/notification_service.py:35`):
   - Loads the `Song`, the adding `User`, and the `Playlist`, raising `ValueError` (→ HTTP 400 at the route) if any is missing.
   - If the song isn't already in `playlist.songs`, appends it and commits — this is the actual "add to playlist" write, done via the SQLAlchemy `secondary=playlist_entries` relationship rather than a raw insert (so `position`/`added_by`/`added_at` on the association row are left at their column defaults here, unlike the raw `playlist_entries.insert()` calls used in `seed_data.py` and the tests).
   - If `song.shared_by != added_by_user_id` (i.e., someone other than the original sharer added it), it calls `create_notification()`.

3. **`create_notification()`** (`services/notification_service.py:13`) builds and commits a `Notification` row addressed to `song.shared_by`, with `notification_type="song_added_to_playlist"` and a human-readable `body` string built from `adder.username`, `song.title`, and `playlist.name`.

4. Later, the sharer retrieves it via **`GET /users/<user_id>/notifications`** → `routes/users.py:29` → `get_notifications()` (`services/notification_service.py:113`), which queries `Notification` by `user_id` (optionally filtered to unread) ordered newest-first, and serializes each with `to_dict()`.

Note the asymmetry: `rate_song()` in the same file performs a very similar upsert (create-or-update a `Rating`) but never calls `create_notification()` — rating a friend's song produces no notification, only adding it to a playlist does. This is one of the app's five tracked open issues (see `README.md`), and it's visible directly by comparing the two functions side by side in `notification_service.py`.

## Patterns observed

- **Thin routes, fat services.** No route contains a DB query or business rule directly — every route's body is "parse input → call one service function → shape JSON," with domain errors always surfaced as `ValueError`. This makes the service layer the single place to look for logic (and bugs), which lines up with the README's own guidance that "the bugs live in the `services/` layer."
- **`to_dict()` on the model, not a separate serializer.** Every model is responsible for its own JSON shape. Convenient, but it means presentation concerns (e.g. what a feed item includes) are coupled to the model class.
- **Local imports to dodge circular imports.** `notification_service.add_to_playlist()` imports `Playlist` and `get_playlist_songs` inside the function body rather than at module top, since `playlist_service` and `notification_service` both sit at the same layer and could otherwise import each other.
- **No batching / possible N+1 queries.** Both `feed_service` functions and `notification_service.add_to_playlist()` do per-row `db.session.get()` lookups inside loops or after a query, rather than joining or batch-loading. Fine at seed-data scale, worth revisiting if the feed needs to scale.
- **Consistent "raise `ValueError` → 404/400" contract** between services and routes is the app's only error-handling convention — there's no custom exception hierarchy, and every route hand-rolls the same `try/except ValueError` block.
- **Tests double as bug documentation.** Rather than just asserting correct behavior, the test suite's docstrings/comments explicitly describe the wrong behavior a bug produces (e.g. "Bug causes this to return 4", "bug causes it to be 3"), and `seed_data.py`'s listening-event timestamps are deliberately split into "recent" vs. "older" buckets to exercise the exact recency boundary in `feed_service`. The tests were clearly written as regression checks for the five issues tracked in `README.md` before those issues were fixed.
