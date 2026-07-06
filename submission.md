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

## AI usage
I used claude sonnet to help me to understand the codebase and to explain the function specifics.

## Root Cause Analysis

### Issue #1 — "My listening streak keeps resetting" (`streak_service.py`)

**How I reproduced it**
Set up the virtual environment and ran the existing suite: `pytest tests/test_streaks.py -v`. Four of the five tests passed; `test_streak_increments_on_sunday` failed. That test builds two consecutive `update_listening_streak()` calls — Saturday (`weekday() == 5`) then Sunday (`weekday() == 6`) — and asserts the streak goes `1 → 2`. The actual result was `1 → 1`. So the trigger condition is: two consecutive daily listens where the second one falls on a Sunday. No manual DB/API reproduction was needed since the test already isolated the exact input sequence (two `datetime`s one calendar day apart, second one a Sunday) and diffed expected vs. actual for me.

**How I found the root cause**
Only one file was in play: `services/streak_service.py`, specifically `update_listening_streak()`. I first read the docstring's stated rules (never listened → 1; listened today → no change; listened yesterday → increment; gap > 1 day → reset), then read the function body line by line and compared each branch against those four rules. The `if days_since_last == 0` and `else` branches matched their rules exactly. The `elif` branch was the mismatch: `elif days_since_last == 1 and today.weekday() != 6`. The docstring's "listened yesterday → increment" rule has no mention of weekday at all, so the extra `and today.weekday() != 6` clause was the moment I knew I'd found the actual cause, not just a suspicious area — it's a condition the spec doesn't describe, sitting on the exact branch the failing test exercises. I confirmed there was no hidden justification for it by grepping the whole repo for `weekday` — the only hit outside this line and the test file itself is this one condition, so it isn't referencing some other documented weekly-reset feature.

**The root cause**
In the `elif` branch that's supposed to handle "listened on a consecutive day → increment the streak," the condition was `days_since_last == 1 and today.weekday() != 6`. `datetime.weekday()` returns `6` for Sunday. So whenever the current listen fell exactly one day after the last one *and* that day was a Sunday, the second half of the `and` evaluated to `False`, the whole `elif` was skipped, and execution fell through to the `else` branch (`user.listening_streak = 1`) — the same branch meant for "more than one day has passed." A perfectly consecutive streak was silently treated as a broken one, once every week, with no such exception documented anywhere in the code or docstring.

**My fix and side-effect check**
Fix (to be applied by hand, not by me, per the earlier instruction not to edit code files directly): remove the `and today.weekday() != 6` clause so the branch reads `elif days_since_last == 1:` — leaving `days_since_last == 1` as the sole, sufficient condition for incrementing, matching the docstring exactly. After making that change, re-run the full `test_streaks.py` file (not just the Sunday test) to confirm: same-day dedup, first-ever-listen, consecutive-day increment, and skipped-day reset all still pass, since the edit only removes a condition from one branch and doesn't touch the other branches or the `days_since_last` calculation itself. Also worth re-checking `get_streak()` and the `/users/<user_id>/streak` route afterward — they only read `listening_streak` back, so they don't need code changes, but they're the visible surface a user would use to confirm the fix end-to-end via the API.

### Issue #3 — "The same song keeps showing up twice in search" (`search_service.py`)

**How I reproduced it**
Started the same way as Issue #1: ran the pinned suite, `pytest tests/test_search.py -v`. All 5 tests passed, including `test_search_no_duplicates_multi_tag_song`, whose comment explicitly says "bug causes it to be 3" — so the test that was supposed to catch this bug wasn't catching it. Rather than conclude "no bug," I reproduced the exact fixture scenario manually (a song with 3 tags, searched by title) at two levels: through `search_songs()` directly (1 result, no duplicates — matching the passing test), and by compiling `search_songs()`'s exact SQL statement and executing it directly against the DB connection, bypassing SQLAlchemy's ORM entity hydration entirely. That second, lower-level check returned **3 identical raw rows** for the one 3-tagged song. So the duplication is genuinely happening at the SQL layer — it's just not reaching the JSON response. I also checked whether a 5-tag song or a fresh session (`db.session.expunge_all()` + `close()` before querying, to rule out identity-map caching from the setup step) changed anything — they didn't; still 1 result every time at the ORM/output layer, 1-row-per-tag every time at the raw-SQL layer.

**How I found the root cause**
The only file involved is `services/search_service.py`, specifically the query in `search_songs()`:
```python
db.session.query(Song)
    .outerjoin(song_tags, Song.id == song_tags.c.song_id)
    .filter(db.or_(Song.title.ilike(...), Song.artist.ilike(...)))
```
Once I had proof the join fans out rows at the SQL level (3 rows for 3 tags) but the ORM collapses them before they reach `to_dict()`, the key question became "why does the ORM collapse them, and is that intentional?" I confirmed that SQLAlchemy's `Query(Entity).all()` automatically de-duplicates hydrated rows by primary key whenever the query selects full mapped entities — this is a general library behavior, not something this code arranges or even mentions. That told me the join's row-multiplication was never actually *handled* by this code; it's silently absorbed by an ORM implementation detail one layer up. From there I checked what the join is actually *for*: the `WHERE` clause only ever references `Song.title`/`Song.artist`, never `song_tags`, and no column from `song_tags` is selected or read anywhere afterward — tags are populated separately in `to_dict()` via `song.tags`, a distinct `lazy="subquery"` relationship on `Song`. That's the moment I was confident the join wasn't a slightly-wrong filter (e.g. wrong join key) but was simply unnecessary — it contributes nothing to the query except the row fan-out.

I also tested and ruled out the tempting fix of swapping `.outerjoin()` for `.join()` (inner join): on a song with zero tags, that dropped it from the results entirely (`INNER JOIN results: ['Crown Heights Anthem']` vs. `OUTER JOIN results: ['Midnight Drive', 'Crown Heights Anthem']`), which would have broken `test_search_no_duplicates_no_tag_song`. Inner vs. outer only changes what happens when there are zero matching `song_tags` rows (drop vs. keep-with-NULLs); it does nothing about the *multiple*-match case, which is what actually causes fan-out. That ruled out "wrong join type" as the root cause and confirmed it further down to "this join shouldn't be here at all."

**The root cause**
`search_songs()` joins `Song` to the `song_tags` association table via `Song.id == song_tags.c.song_id`, but the join key is on the "many" side of a one-to-many relationship (one song can have many `song_tags` rows). A `LEFT OUTER JOIN` against the many side produces one result row per matching row — so a song with N tags genuinely produces N rows at the SQL level, confirmed by executing the compiled statement directly (3 identical rows for a 3-tag song). Nothing in the query needs this join: the `WHERE` clause filters only on `Song.title`/`Song.artist`, and no `song_tags` column is ever selected or consumed — tags are loaded independently via the `song.tags` relationship inside `to_dict()`. The only reason this fan-out isn't currently visible in the API response is that SQLAlchemy's ORM happens to de-duplicate fully-hydrated entity results by primary key during `Query.all()` — an incidental library behavior the code doesn't rely on intentionally or defensively (no `.distinct()`, no comment explaining it). So the precise defect is: **an unnecessary join on the many side of a one-to-many relationship, included for no filtering or selection purpose, that produces one duplicate row per associated tag** — currently masked, not fixed, by ORM entity uniquing.

**My fix and side-effect check**
Fix (to be applied by hand): delete the `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` line entirely, leaving:
```python
def search_songs(query: str) -> list[dict]:
    results = (
        db.session.query(Song)
        .filter(
            db.or_(
                Song.title.ilike(f"%{query}%"),
                Song.artist.ilike(f"%{query}%"),
            )
        )
        .all()
    )
    return [song.to_dict() for song in results]
```
This removes the row fan-out at its source instead of continuing to depend on the ORM to paper over it, so correctness no longer hinges on an undocumented library behavior. I verified this against all three tag-count cases before recommending it: a 0-tag song, a 1-tag song, and a 3-tag song each returned exactly 1 result with the correct `tags` list (`[]`, `['rap']`, `['rap', 'hip-hop', 'boom bap']`). Side effects checked: `to_dict()`'s tag serialization is untouched since it reads `song.tags` (the separate relationship), not anything from this query's join, so tag data in the response is unaffected; `get_song()` in the same file doesn't use this query at all; and the route (`routes/songs.py`'s `/songs/search`) only calls `search_songs()` and reshapes the list into JSON, so no route change is needed. After applying the edit, re-run `pytest tests/test_search.py -v` to confirm all 5 tests still pass — this time because the query is structurally incapable of duplicating, not because the ORM happens to hide it.

### Issue #5 — "The last song in a playlist never shows up" (`playlist_service.py`)

**How I reproduced it**
Ran `pytest tests/test_playlists.py -v`. `test_playlist_returns_all_songs` failed — its fixture seeds a playlist with 5 songs at positions 1–5, and the assertion `assert len(songs) == 5` got 4 instead, with the docstring/comment on that test already flagging "Bug causes this to return 4." `test_playlist_returns_songs_in_order` (checking titles equal `["Track 1", ..., "Track 5"]`) failed for the same reason — the returned list was one short. `test_empty_playlist_returns_empty_list` passed, which was itself a useful data point: the bug isn't a crash on empty input, it specifically drops one real element when there is one.

**How I found the root cause**
Only one function does this query: `get_playlist_songs()` in `services/playlist_service.py`. The query itself — join to `playlist_entries`, filter by `playlist_id`, order by `position` ascending — was correct and matched the docstring ("returned in the order they were added"). The mismatch was in the very last line of the function, after the query already had all the right rows: `return [song.to_dict() for song in songs[:-1]]`. That `[:-1]` slice stood out immediately because nothing about it was explained by the query above it or by the function's docstring — in fact the docstring's own "Note" says "This function returns all songs in the playlist," directly contradicted by a slice that drops the last one. That contradiction between the stated contract and the actual return statement was the moment I was confident this was the exact cause, not just a nearby suspicious line — it's a single, isolated operation applied only at the point of serialization, after correct data was already fetched in the correct order.

**The root cause**
`get_playlist_songs()` fetches the correct, correctly-ordered list of `Song` rows for a playlist, but the return statement applies Python slice `songs[:-1]` before mapping to dicts — `[:-1]` means "every element except the last one." Since `songs` is already ordered ascending by `position`, the excluded element is always the song at the highest position, i.e. the last song added to the playlist. This has nothing to do with the database query, joins, or ordering logic — all of that was correct — it's a plain off-by-one truncation bolted onto the output at the last possible moment, silently dropping one real, valid result on every non-empty playlist.

**My fix and side-effect check**
The user applied the fix directly: changed `return [song.to_dict() for song in songs[:-1]]` to `return [song.to_dict() for song in songs]`, removing the slice so every fetched song is serialized. I confirmed this is the complete fix, not just a test-passing patch, by checking three things beyond the test run: (1) re-ran `pytest tests/test_playlists.py -v` — all 3 tests pass, including the previously-failing count and ordering checks; (2) grepped the codebase for other callers of `get_playlist_songs()` and other `[:-1]`/`[1:]` slice patterns — the only real caller is `routes/playlists.py`'s `GET /playlists/<id>/songs` route (a second reference in `notification_service.py` is an import that's never actually called, so it wasn't relying on the old truncated behavior either), and no other file has a similar slice bug; (3) manually tested the one edge case none of the three tests cover — a playlist with exactly one song. Under the old code, `[:-1]` on a single-element list returns `[]`, meaning a brand-new single-song playlist would have appeared completely empty, a strictly worse symptom than "last song missing." After the fix, that case correctly returns the one song. No other function in `playlist_service.py` or `to_dict()` was touched, so playlist metadata (`get_playlist`) and playlist listing (`get_user_playlists`) are unaffected.
