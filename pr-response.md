# PR Response Doc — CineLog Watchlist Feature

## AI Usage

AI tools were used during this project for codebase orientation, pattern recognition, stress-testing design arguments, and validating conventional commit formats:
- **Codebase Orientation**: AI was used to analyze `models.py` and `services/collection_service.py` to identify existing domain conventions, such as `verb_to_noun` function naming, custom exception hierarchies (`FilmNotFoundError`, `AlreadyInCollectionError`), and database deduplication patterns.
- **Stress-Testing Design Arguments**: For Comments 4 and 5, AI was consulted as a reviewer persona to challenge initial positions on default visibility (`public=True`) and watchlist sort order (`date_added` descending). The AI highlighted the tradeoff of accidental public exposure for private users and the utility of alphabetical sorting for static lists, which informed the final nuanced responses incorporating optional parameters and client-side sorting rationale.
- **Commit History Verification**: AI was used to inspect `git log --oneline` output against Conventional Commits specs to ensure imperative verbs, appropriate prefixes (`feat:`, `fix:`, `test:`, `docs:`), and single logical change scoping per commit.

---

## Comment 1 — Rename

**What I did:**
Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to adhere to CineLog's project-wide `verb_to_noun` naming convention (matching `add_to_collection()`). Updated all call sites in `routes/watchlist/watchlist.py` as well as relevant docstrings and comments.

**How I verified:**
Conducted a project-wide search (`grep_search`) for `save_to_watchlist` across all source files and test suites to confirm no stale references remained. Executed pytest (`.venv/bin/pytest tests/ -v`) to verify routes and services run cleanly under the updated function name.

---

## Comment 2 — Deduplication

**What I did:**
Added deduplication check logic to `add_to_watchlist()` in `services/watchlist_service.py` modeled directly after `add_to_collection()` in `services/collection_service.py`. Defined a custom `AlreadyInWatchlistError` exception class. Before creating a new `WatchlistEntry`, the service queries `WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()`. If an entry exists, `AlreadyInWatchlistError` is raised. Updated `routes/watchlist/watchlist.py` to catch `AlreadyInWatchlistError` and return an HTTP `400 Bad Request` with an informative JSON error message.

**How I verified:**
Implemented `test_add_to_watchlist_duplicate_raises` in `tests/test_watchlist.py` which attempts to add the same film twice for a user and asserts that `AlreadyInWatchlistError` is raised while the total count in the database remains exactly 1.

---

## Comment 3 — Missing Test

**What I did:**
Created a dedicated test suite `tests/test_watchlist.py` modeled after `tests/test_collection.py`. Implemented `test_add_to_watchlist_nonexistent_film_raises`, which passes a non-existent `film_id` UUID (`"00000000-0000-0000-0000-000000000000"`) to `add_to_watchlist()` and asserts that `FilmNotFoundError` is raised rather than a database integrity error.

**How I verified:**
Ran `.venv/bin/pytest tests/test_watchlist.py -v` and verified that `test_add_to_watchlist_nonexistent_film_raises` passes as part of the 10-test suite.

---

## Comment 4 — Default Visibility

**My position:**
Default `public` to `True` on watchlist entries, but accept an optional `public` boolean parameter in `add_to_watchlist()` and `POST /watchlist/<user_id>/add` to grant callers explicit control over entry privacy.

**Reasoning:**
CineLog is inherently a social film-tracking and discovery platform. The primary user workflow revolves around community interaction, sharing film recommendations, and viewing public user profiles. Defaulting watchlist entries to `public=True` minimizes friction for the vast majority of users who want their watchlists visible to friends and community members. Requiring users to opt into public visibility for every added film would create unnecessary UX friction and lead to empty public profiles. However, offering a `public` parameter allows privacy-conscious callers or UI toggles to explicitly mark specific entries as private (`public=False`) without changing the sensible platform default.

**Tradeoff acknowledged:**
The trade-off of defaulting to `public=True` is the potential risk of unintended exposure if a user expects their watchlist to be private by default. If a user adds a film with sensitive or personal significance without realizing the default is public, it becomes visible to others. Conversely, defaulting to `public=False` would protect user privacy unconditionally but would cripple social discovery features and require extra API interaction to publish items. Providing `public=True` as a sensible default paired with an explicit `public` parameter strikes the optimal balance between social network dynamics and individual user privacy control.

---

## Comment 5 — Sort Order

**My position:**
Maintain `date_added` descending (newest added first) as the default backend sort order for watchlist entries, while recognizing title-alphabetical sorting as a client-side layout responsibility.

**Reasoning:**
A watchlist is fundamentally a dynamic queue representing a user's evolving interest over time. When users open their watchlist, their primary question is "What did I save recently?" or "What do I want to watch next?" Sorting by `date_added` descending prioritizes recent intent and ensures consistency across CineLog's domain services, matching `get_collection()` in `collection_service.py` which also returns entries sorted by `date_added` descending. Establishing consistent backend sorting patterns across resources simplifies client integration and developer mental models.

**Engagement with reviewer's point:**
The maintainer recommended sorting watchlists alphabetically by title (`Film.title.asc()`). While alphabetical sorting is valuable for browsing a static directory or catalog (e.g. searching through hundreds of archived titles), it obscures temporal context. If a user adds a film titled *"Alien"*, an alphabetical sort buries it at the top regardless of when it was added, making it hard to find newly saved titles. Providing a recency-sorted list from the API allows frontend applications to easily apply secondary client-side sorting (e.g. alphabetical, release year, genre filter) as needed, whereas a fixed alphabetical backend sort destroys recency metadata order.

---

## Comment 6 — Rebase

**What conflicted:**
1. A merge conflict occurred in `.gitignore` due to parallel creation on `main` and `feature/watchlist`.
2. A database schema incompatibility existed: while `feature/watchlist` was open, a refactor merged to `origin/main` migrating `Film.id` and `CollectionEntry.film_id` from integers to UUID strings (`db.String(36)`). `WatchlistEntry.film_id` on `feature/watchlist` still referenced integer foreign keys.

**How I resolved it:**
1. Resolved the `.gitignore` conflict during `git rebase origin/main` by combining entries and staging the resolved file.
2. Updated `WatchlistEntry.film_id` in `models.py` to `db.String(36)` foreign key referencing `film.id`.
3. Updated `services/watchlist_service.py` type hints and docstrings to accept UUID string identifiers.
4. Updated `tests/test_watchlist.py` fixtures and assertions to test against UUID string film IDs (`"00000000-0000-0000-0000-000000000000"`).

**How I verified no conflict remains:**
Executed `git status` to verify a clean working tree with no pending merges or unresolved files. Executed `.venv/bin/pytest tests/ -v` to confirm all 10 unit tests pass cleanly against the updated UUID database schema. Checked `git log --oneline` to ensure no merge commits exist on the branch.

---

## Stretch Features

1. **`remove_from_watchlist()` Service & Endpoint**:
   Implemented `remove_from_watchlist(user_id, film_id)` in `services/watchlist_service.py` following CineLog's `remove_from_collection()` pattern. Added `NotInWatchlistError` exception when trying to remove an unlisted film. Exposed endpoint `DELETE /watchlist/<user_id>/<film_id>` in `routes/watchlist/watchlist.py` returning 200 on success or 404 when not found.
2. **Additional Edge Case Test**:
   Implemented `test_remove_from_watchlist_not_in_watchlist_raises` in `tests/test_watchlist.py` to test removing a film not present in the user's watchlist, verifying that `NotInWatchlistError` is correctly raised and unhandled database exceptions are prevented.
3. **Visibility Toggle Parameter**:
   Added `public=True` parameter to `add_to_watchlist()` and updated `POST /watchlist/<user_id>/add` route to accept optional `"public": false` in the JSON request body. Added unit test `test_add_to_watchlist_custom_visibility` verifying private entry creation.

---

## PR Description

### Feature Overview
This PR implements the Watchlist feature for CineLog, allowing users to save films to watch later, retrieve their watchlist, manage entry visibility, and remove films from their list.

**Key Endpoints & Functions:**
- `POST /watchlist/<user_id>/add`: Save a film to watchlist (accepts optional `"public": bool`).
- `GET /watchlist/<user_id>`: Retrieve all films on a user's watchlist.
- `DELETE /watchlist/<user_id>/<film_id>`: Remove a film from a user's watchlist.
- `add_to_watchlist(user_id, film_id, public=True)`: Core service business logic with deduplication checks.
- `remove_from_watchlist(user_id, film_id)`: Service function to delete watchlist entries.

### Key Design Decisions
1. **Default Visibility (`public=True`)**: Watchlist entries default to public to support CineLog's social film discovery features. Callers can explicitly pass `public=False` for private entries.
2. **Sort Order (`date_added` descending)**: Watchlist queries return films ordered by addition recency (newest first), ensuring consistency with `get_collection()` recency ordering.

### Manual Testing Instructions
1. **Activate Virtual Environment & Run Tests**:
   ```bash
   source .venv/bin/activate
   pytest tests/ -v
   ```
2. **Start Flask Server**:
   ```bash
   python app.py
   ```
3. **Test REST API with `curl`**:
   - Add film to watchlist:
     ```bash
     curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
          -H "Content-Type: application/json" \
          -d '{"film_id": "<film_uuid>", "public": true}'
     ```
   - Get user watchlist:
     ```bash
     curl -X GET http://127.0.0.1:5000/watchlist/<user_id>
     ```
   - Remove film from watchlist:
     ```bash
     curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/<film_uuid>
     ```

---

## Commit History (`git log --oneline`)

```text
c26a279 docs: add pr-response.md with review comments, design decisions, and PR description
370d337 fix: update WatchlistEntry film_id to UUID after main branch refactor
556ed31 test: add test suite for watchlist service including nonexistent film test
217e452 fix: rename save_to_watchlist to add_to_watchlist per naming convention
cdc84a4 docs: add .gitignore to exclude virtualenv and db files
936f494 fix: update film retrieval method to use db.session.get in collection and watchlist services
63c0ea4 feat: add watchlist model and add_to_watchlist endpoint
```
