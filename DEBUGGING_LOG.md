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


## Bug #2: Incorrect Hype Ratio

**Expected behavior:** The Hype ratio should represent the proportion of songs classified as Hype compared to the total number of songs.

**Actual behavior:** The application displayed a Hype ratio of 1.00 despite having only 11 Hype songs out of 22 total songs.

**AI-assisted debugging hypothesis:** The calculation was dividing the number of Hype songs by itself instead of the total number of songs.

**File:** playlist_logic.py

**Line:** 119

**Original code:** `total = len(hype)`

**Corrected code:** `total = len(all_songs)`

**Explanation:** The original calculation only counted Hype songs in the denominator. The corrected calculation includes songs from the Hype, Chill, and Mixed playlists.

**Retest results:**

- Total songs: 22
- Hype songs: 11
- Expected Hype ratio: 0.50
- Actual Hype ratio after correction: 0.50
- Test result: Passed

**Conclusion:** The corrected calculation successfully reports the expected Hype ratio for the current playlist. Duplicate song handling will be investigated separately.

## Bug #3: Incorrect Average Energy

**Expected behavior:** The average energy should include the energy levels of songs from the Hype, Chill, and Mixed playlists.

**Actual behavior:** The application displayed an average energy of 4.05 because it only summed the energy levels of Hype songs while dividing by the total number of songs.

**AI-assisted debugging hypothesis:** The energy calculation was iterating over the wrong list of songs.

**File:** playlist_logic.py

**Original code:** `total_energy = sum(song.get("energy", 0) for song in hype)`

**Corrected code:** `total_energy = sum(song.get("energy", 0) for song in all_songs)`

**Explanation:** Replacing `hype` with `all_songs` ensures that the calculation includes energy levels from all three playlists.

**Retest results:**

- Original average energy: 4.05
- Updated average energy: 5.73
- Expected improvement: Average energy includes all playlists.
- Observed result: Average energy increased as expected.

**Conclusion:** The corrected calculation includes songs from all three playlists. Duplicate handling and independent numerical verification remain to be completed.
