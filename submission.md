# Mixtape Bug Fix Report
# Commit history:
<img width="573" height="339" alt="Screenshot 2026-07-07 at 11 05 31 PM" src="https://github.com/user-attachments/assets/28d8ca56-33a4-4b41-9173-65c82a0a3e93" />

# git log --oneline result
<img width="801" height="95" alt="Screenshot 2026-07-07 at 11 14 57 PM" src="https://github.com/user-attachments/assets/44e774b3-b6c7-458f-8690-f4c80cf4cb04" />

# AI Usage

I used ChatGPT during the debugging process to help explain unfamiliar sections of the codebase and to verify my understanding of several bugs.

One use was tracing the listening streak logic. ChatGPT helped explain how Python's `weekday()` function works and why the condition only failed on Sundays. After that explanation, I verified the logic myself by reading the `update_listening_streak()` function and confirming that Sunday corresponds to `weekday() == 6`.

I also used ChatGPT while investigating duplicate search results. It suggested looking for SQL joins that could duplicate rows. I followed that advice by reviewing `search_service.py` and confirmed that the query unnecessarily joined the `song_tags` table even though the search only filtered by title and artist.

In another case, ChatGPT initially pointed out that a reported notification bug was probably not located in `playlist_service.py`. I verified this myself by examining the file and confirming that it contained only playlist retrieval logic and no rating or notification functionality. That helped me continue searching in the appropriate part of the codebase instead of assuming the first file contained the bug.


## 1. Codebase Architecture Map

### Main Files and Their Roles

**app.py**

- Creates and configures the Flask application using the application factory (`create_app()`).
- Initializes the SQLAlchemy database.
- Registers the application's blueprints (`songs`, `playlists`, `users`, and `feed`).
- Creates database tables during startup.

**routes/**

- Defines the API endpoints.
- Receives HTTP requests and calls the appropriate service functions.
- Returns JSON responses to the client.

**services/search_service.py**

- Implements song search functionality.
- Queries the database for songs that match a title or artist search.
- Returns matching song objects.

**services/feed_service.py**

- Generates the "Friends Listening Now" feed.
- Retrieves recent listening events from a user's friends.
- Builds the general activity feed.

**services/streak_service.py**

- Records listening events.
- Updates each user's listening streak based on consecutive listening days.
- Retrieves a user's current streak.

**services/playlist_service.py**

- Creates playlists.
- Retrieves playlist metadata.
- Returns songs within a playlist in playlist order.
- Retrieves playlists created by a user.

**models.py**

- Defines the application's database models, including Users, Songs, Playlists, ListeningEvents, Tags, and the relationship tables connecting them.

---

### Example Data Flow: Friends Listening Now

1. A client sends a request to:

   `GET /feed/<user_id>/listening-now`

2. The feed route calls `get_friends_listening_now()` in `services/feed_service.py`.

3. The service:
   - Retrieves the current user.
   - Gets the user's friends.
   - Queries `ListeningEvent` for each friend's recent listening activity.
   - Retrieves the associated `Song` and `User` records.
   - Removes duplicate entries so only each friend's most recent listen appears.
   - Returns the completed feed to the route.

4. The route serializes the response as JSON and returns it to the client.

This flow separates routing from business logic, with the services responsible for querying the database and preparing response data.

---

# 2. Root Cause Analysis

## Issue 1 – Listening streak resets on Sundays

### Reproduction Steps

1. Listen to music every day through Saturday.
2. Reach a multi-day streak.
3. Listen again on Sunday.
4. Check `GET /users/<user_id>/streak`.

Expected:
The streak increases by one.

Actual:
The streak resets to 1.

### Navigation Strategy

I started by looking at the streak endpoint, then followed the request into `services/streak_service.py`. The `record_listening_event()` function immediately called `update_listening_streak()`, so I focused on that function. After reviewing each condition that changed the streak, I found the comparison involving `today.weekday()`.

### Root Cause

Inside `update_listening_streak()`, the code only incremented the streak when:

```python
days_since_last == 1 and today.weekday() != 6
```

Python represents Sunday as `weekday() == 6`.

As a result, when a user listened on consecutive days from Saturday to Sunday, the increment condition failed. Execution fell into the `else` branch, which reset the streak to 1 even though no day had been skipped.

### Fix

I removed the unnecessary weekday check so the streak increments whenever the previous listen occurred exactly one calendar day earlier.

### Side-Effect Check

I verified that:

- listening multiple times on the same day still leaves the streak unchanged,
- consecutive weekdays still increment correctly,
- skipping more than one day still resets the streak to 1.

---

## Issue 2 – Friends Listening Now shows yesterday's listens

### Reproduction Steps

1. A friend listens late in the evening.
2. Open the Friends Listening Now feed the next morning.
3. Compare the feed with the friend's actual listening history.

Expected:
Only friends who listened today appear.

Actual:
Friends who listened yesterday evening still appear until the same time the following day.

### Navigation Strategy

I traced the feed endpoint into `services/feed_service.py` and reviewed the query used by `get_friends_listening_now()`. The filtering logic used a calculated cutoff time, which matched the symptoms described in the bug report.

### Root Cause

The service defined:

```python
RECENT_THRESHOLD = timedelta(hours=24)
```

and filtered listening events newer than:

```python
datetime.now(timezone.utc) - RECENT_THRESHOLD
```

This returns listens from the previous 24 hours rather than listens from the current calendar day.

For example, an event at 11:00 PM yesterday is still within the last 24 hours at 9:00 AM today, so it incorrectly appears in the feed.

### Fix

I changed the cutoff to the beginning of the current day instead of "24 hours ago," ensuring that only today's listening events are returned.

### Side-Effect Check

I confirmed that:

- today's listens still appear,
- multiple listens from the same friend are still deduplicated,
- the separate activity feed remains unchanged because it intentionally displays historical activity.

---

## Issue 3 – Duplicate songs appear in search results

### Reproduction Steps

1. Search for a song title such as "Anthem."
2. Review the search results.

Expected:
Each matching song appears once.

Actual:
Some songs appear two or three times.

### Navigation Strategy

I began with the search endpoint and followed it into `services/search_service.py`. While reviewing the query, I noticed an unnecessary join to the song-tag relationship even though the search only filtered by song title and artist. That explained why duplicates only occurred for certain songs.

### Root Cause

The query performed an outer join with the `song_tags` table.

If a song had multiple associated tags, SQL returned one row for each matching tag. Since the query did not use `DISTINCT`, the same song appeared multiple times in the result set.

Songs with only one tag appeared once, while songs with multiple tags appeared multiple times.

### Fix

I removed the unnecessary join because tag information was not used in the search filter. An alternative solution would have been adding `DISTINCT`, but removing the join simplified the query.

### Side-Effect Check

I verified that:

- searching by title still works,
- searching by artist still works,
- songs without tags still appear correctly,
- each matching song appears exactly once.

---

## Issue 4 – Playlist always hides the newest song

### Reproduction Steps

1. Open a playlist.
2. Count the songs.
3. Add another song.
4. Refresh the playlist.

Expected:
Every song is displayed.

Actual:
The newest song is always missing.

### Navigation Strategy

I inspected `services/playlist_service.py` because the issue occurred when retrieving playlist contents. After reviewing the query, I noticed the returned list was being sliced immediately before being converted into dictionaries.

### Root Cause

The function returned:

```python
songs[:-1]
```

which excludes the final element of the list.

Since songs are ordered by position, the last element is the newest song added to the playlist.

### Fix

I removed the slice so the function returns every song.

### Side-Effect Check

I confirmed that:

- playlists with one song now return one song,
- playlists with multiple songs return every entry,
- the ordering of songs remains unchanged.

---

# 3. Commit History

Branch:

`bugfix/mixtape`

Commits:

- `fix:it was increasing the streak if the last listen was yesterday and today is not Sunday`
- `fix: it should have been just today instead of last 24 hoursso i changed timedelta(hours=24`
- `fix: joining Song to song_tags, if one song has 3 tags, the SQL result can contain that same song 3 times`
- `fix: the playlist songs endpoint intentionally slices off the final song before returning results`

<img width="573" height="339" alt="Screenshot 2026-07-07 at 11 05 31 PM" src="https://github.com/user-attachments/assets/df0b2f46-2cb9-4d1e-b858-09d7d7237b83" />


