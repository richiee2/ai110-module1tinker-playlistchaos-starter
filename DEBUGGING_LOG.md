# Playlist Chaos — Week 1 Debugging Log

## Bug #1: Partial-Match Search

**Expected behavior:** Searching for a partial artist name should return matching songs regardless of capitalization.

**Actual behavior:** Searching for "the weeknd" returned Blinding Lights, but searching for "week" did not return the song.

**AI-assisted debugging hypothesis:** The substring comparison was being performed in the wrong direction.

**File:** playlist_logic.py

**Line:** 171

**Original code:** `if value and value in q:`

**Corrected code:** `if value and q in value:`

**Explanation:** The original code checked whether the entire artist name existed within the search query. Reversing the comparison allows the search query to match part of the artist's name.

**Retest results:**

- week — Passed
- the weeknd — Passed
- WEEK — Passed
- Weeknd — Passed
- queen — Passed
- que — Passed

**Conclusion:** All six retests passed. The correction successfully supports partial and case-insensitive artist searches.