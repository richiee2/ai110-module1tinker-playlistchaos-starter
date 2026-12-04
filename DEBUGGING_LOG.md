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

## Bug #4: Incorrect Unique Song Counting

**Expected behavior:** Playlist statistics should count each unique song only once, even when duplicate songs are added.

**Actual behavior:** Adding Hotel California twice increased the total song count from 22 to 24 and incorrectly affected the Hype ratio, average energy, and artist count.

**AI-assisted debugging hypothesis:** The statistics function combined all playlist entries without checking for duplicate songs.

**File:** playlist_logic.py

**Function:** compute_playlist_stats()

**Original code:** The function used `all_songs.extend(songs)` to combine playlist entries without checking for duplicates.

**Correction:** Created a `unique_playlists` dictionary and a `seen` set to identify duplicate songs using normalized titles and artists.

**Initial testing issue:** The first implementation created a collection of unique songs but continued calculating statistics using the original playlists. This was corrected by replacing the original playlist references with `unique_playlists`.

**Implementation decision:** When duplicate songs exist, the first occurrence is retained for statistical calculations. The original playlist entries are not deleted.

**Retest results:**

| Statistic | Duplicate-song test | New-song test |
|---|---:|---:|
| Total songs | 22 | 23 |
| Hype songs | 11 | 12 |
| Chill songs | 6 | 6 |
| Mixed songs | 5 | 5 |
| Hype ratio | 0.50 | 0.52 |
| Average energy | 5.73 | 5.83 |

**Test result:** Passed.

**Conclusion:** The corrected function excludes duplicate songs from statistical calculations while continuing to count genuinely new songs. This debugging process demonstrated the importance of reviewing variable references and testing AI-assisted code changes before committing them.

## Bug #5: Incorrect Lucky Pick Behavior

**Expected behavior:** Lucky Pick should select songs from the playlist chosen by the user, include all three playlists when Any is selected, and safely handle empty playlists.

**Actual behavior:** Mixed songs were excluded from Any mode, Mixed was unavailable in the dropdown, and selecting from an empty playlist caused an IndexError.

**AI-assisted debugging hypothesis:** The Lucky Pick function excluded the Mixed playlist, and the random selection function did not check whether the song list was empty.

**Files:** playlist_logic.py and app.py

**Functions:** lucky_pick(), random_choice_or_none(), and lucky_section()

**Corrections:**

- Added Mixed songs to the Any selection mode.
- Added a separate condition for Mixed-only selection.
- Added an empty-list check before random selection.
- Added Mixed to the Streamlit dropdown options.

**Retest results:**

- Any mode with only Mixed songs: Passed.
- Empty playlist returning None: Passed.
- Mixed-only terminal selection: Passed.
- Mixed dropdown availability: Passed.
- Five consecutive Mixed selections: All returned Mixed songs.

**Conclusion:** Lucky Pick now supports all three playlist categories and safely handles empty song lists. Controlled terminal testing helped identify problems that were not immediately noticeable during regular application testing.

## Bug #6: Inconsistent Input Normalization

**Expected behavior:** Song inputs should be normalized consistently by removing unnecessary spaces and converting comparison-based fields to lowercase.

**Actual behavior:** Artist and genre were normalized correctly, but tags retained uppercase letters and unnecessary spaces.

**AI-assisted debugging hypothesis:** The normalize_song() function converted string tags into a list without applying whitespace removal or lowercase conversion.

**File:** playlist_logic.py

**Function:** normalize_song()

**Corrections:**

- Removed unnecessary whitespace from tags.
- Converted all string tags to lowercase.
- Removed empty tags.
- Filtered out non-string tags.
- Preserved original song title capitalization for display purposes.

**Retest results:**

- Uppercase tags: Passed.
- Tags containing extra spaces: Passed.
- Empty tags: Passed.
- Single-string tag: Passed.
- Missing tags: Passed.
- Streamlit interface test: Passed.

**Conclusion:** The application now normalizes tags consistently without changing the other song fields. Both terminal and interface testing confirmed the correction. The effect of inconsistent tags on mood classification was not independently established.

## Code Refactoring: Playlist Statistics

**File:** playlist_logic.py

**Original function:** compute_playlist_stats()

**New helper function:** remove_duplicate_songs()

**Purpose:** Improve code readability, maintainability, and organization without changing application behavior.

**Original design:** The compute_playlist_stats() function handled both duplicate song detection and statistical calculations.

**Refactoring changes:**

- Extracted duplicate detection into a separate helper function.
- Reduced the complexity of compute_playlist_stats().
- Improved separation of responsibilities.
- Preserved the existing duplicate identification rules and first-occurrence selection.
- Preserved all existing statistical calculations.

**Testing results:**

- Original baseline terminal test: Passed.
- Empty playlist test: Passed.
- Cross-playlist duplicate test: Passed.
- Streamlit interface test: Passed.

**Before and after statistics:**

| Statistic | Before | After |
|---|---|---|
| Total songs | 22 | 22 |
| Hype songs | 11 | 11 |
| Chill songs | 6 | 6 |
| Mixed songs | 5 | 5 |
| Hype ratio | 0.50 | 0.50 |
| Average energy | 5.73 | 5.73 |

**Conclusion:** The refactoring improved code organization and reusability while preserving application behavior in all tested scenarios. No new functionality was introduced during this refactoring.