# Songsterr drum track data: shape and counts

Fact-finding for "What does find_song_tab hand back to the AI?" (issue #9) on the song-tab
map, issue #3. Checked on **2026-12-01**, about 20:49 to 20:56 UTC.

This note describes the data a Songsterr tab page loads by itself. It decides nothing.
It updates the Songsterr part of the tab-sites research (branch `research/tab-sites`), which
this note calls "the October note".

Structure and counts only. No bar content is copied here.

## How this was checked

- Camoufox (Playwright Firefox), one browser at a time, `nice -n 19`, 7 s gap plus 12 s settle per page.
- 9 page loads: 3 search pages (`/?pattern=...`) and 6 tab pages. No block, no captcha.
- I never requested an `/api/` URL. The pages call some `/api/` URLs by themselves (`/api/meta/<id>/revisions`,
  `/api/video-points/...`, `/api/search?...`, `/api/bt-request/quota`). Those were only observed.
- Everything was captured passively with `page.on('response')`. No CDN URL was fetched directly.
- The raw captures and the scripts are not in git. The captures hold third-party tab content.
- Playwright could not read the main document body on 2 of 6 tab pages (`NS_ERROR_INVALID_CONTENT_ENCODING`).
  The pages still rendered. Reading `document.getElementById('state').textContent` from the DOM worked every time.

## Songs and tracks used

| Song | songId | revisionId | Kit part | Drum-track views | Tab page that opens it |
|---|---|---|---|---|---|
| La Grange, ZZ Top | 489075 | 8649747 | 6 | 20,708 | `/a/wsa/zz-top-la-grange-drum-tab-s489075t6` |
| Money, Pink Floyd | 15761 | 10424507 | 8 | 14,099 | `/a/wsa/pink-floyd-money-drum-tab-s15761t8` |
| Brick House, Commodores | 32649 | 10261610 | 0 | 6,263 | `/a/wsa/commodores-brick-house-drum-tab-s32649t0` |

Main upload = the result with the most total track views in the search page's embedded state
(473,214 / 1,258,519 / 55,231). Brick House has a newer revision than the October note saw (7808916 then).

## 1. How the data arrives

- **URL:** `https://dqsljvtekg760.cloudfront.net/{songId}/{revisionId}/{image}/{partId}.json`
  - Plain GET. Request headers: `accept: application/json`, `origin` and `referer` = `https://www.songsterr.com`. No cookie.
  - Response: `application/json`, gzip, `cache-control: max-age=31536000`, `x-cache: Hit from cloudfront`,
    `access-control-allow-origin: https://www.songsterr.com`.
- **`{image}` changed since the October note.** Then: `v0-3-2-<16 chars>`. Now:
  `ta.<6 base36 chars>.n0000000000.<22 chars>.v0-3-2-<16 chars>`.
  - The page state holds it twice: `meta.current.image` (whole string) and `meta.current.dataToken` (the part before `.v0-3-2`).
  - The 6 base36 chars decode to a Unix time on a 10-minute mark, 10 to 20 minutes after the page load
    (loads at 20:49 UTC got 21:00:00; loads from 20:50:02 got 21:10:00). The 22 chars stayed the same for the same
    song inside one time bucket and changed with the bucket.
  - So it looks like an expiring signed token. **Not verified:** whether the CDN rejects an expired or missing token,
    and whether the old untokenized path still works. (That needs a direct CDN fetch, which was out of scope.)
- **When it loads:** on page open. Every tab page fetched **all** parts of the song (7, 11 and 7 files) between
  about 1.0 and 2.5 s after navigation, whichever track was on screen. Confirmed on the default (guitar) page for
  La Grange: `6.json` (drums) loaded without any click.
- **URL forms** (all under `/a/wsa/`, allowed by robots):
  - `<slug>-drum-tab-s<songId>t<partId>` opens that part. Verified 3 times.
  - `<slug>-drum-tab-s<songId>` opens `meta.current.popularTrackDrum`. Verified on Money and Brick House.
  - `<slug>-tab-s<songId>` opens `defaultTrack` (a guitar part on La Grange).
  - The slug does not matter: `x-drum-tab-s32649` ended on `commodores-brick-house-drum-tab-s32649`.
- **Trap: more than one "drum" part.** Money has three parts with `instrumentId: 1024`:
  part 8 kit (14,099 views), part 9 "Hi-Hat Overdubs" (2,345), part 10 "Tape Loops & Sound Effects" (19,417).
  `popularTrackDrum` is 10, the sound effects. The kit has 11 drum numbers and 1,762 hits; part 10 has 145 hits on
  side stick, vibraslap, guiro, triangle and two non-GM numbers (82, 83); part 9 is 552 closed hi-hats.
- **Search page:** no `/api/songs` call seen. The 50 results are embedded in `<script id="state">` at
  `songs.songs.list[]`: `songId, artist, title, tracks[{instrumentId, instrument, views, name, difficulty, hash}],
  defaultTrack, popularTrack, popularTrackDrum, isJunk, hasPlayer`. The search page also preloads all 11 parts of a
  demo song (songId 27). Its drum part was used below only as a fourth schema sample.
- **Tab page state** (`meta.current`): `songId, revisionId, image, dataToken, title, artist, tracks[] (adds partId,
  isDrums, isEmpty, title), defaultTrack, popularTrack, popularTrackDrum, views, favoritesCount, isJunk, aiGenerated,
  tags, author, createdAt, latestRevisionId` and more.

## 2. Schema of one part file

Seen across 6 drum-instrument parts (3 kit tracks, Money parts 9 and 10, demo song part 10).

### Top level

| Field | Meaning |
|---|---|
| `songId`, `revisionId`, `partId` | Ids. Same as in the URL |
| `name` | Track name, free text. Empty on Brick House |
| `instrument`, `instrumentId` | "Drums", 1024 |
| `version` | Format version (8 on all) |
| `measures[]` | The bars, in written order |
| `automations.tempo[]` | Tempo points: `measure` (0-based bar index), `position`, `bpm`, `type` (4 = quarter-note beat), sometimes `linear` |
| `automations.gradualTempo` | `true` on the demo song only. Meaning not verified |
| `volume`, `balance` | Mixer settings |
| `strings`, `frets`, `tuningFlat` | Guitar leftovers, no meaning for drums |
| `newLyrics[]` | 5 empty lines on every drum part |

### Measure

| Field | Meaning |
|---|---|
| `voices[]` | Always exactly 1 voice here. A voice has `beats[]` and `rest: true` when the bar is empty |
| `signature` | `[top, bottom]`. **Present only on bar 0 and on bars where it changes.** A reader carries it forward |
| `tripletFeel` | `"8th"`. Swing marker. Seen only on bar 0 (La Grange, all three Money parts). Never reset |
| `marker` | `{text, width}`. Section name. `width` is drawing width |
| `repeatStart` | `true` on the first bar of a repeated span |
| `repeat` | N on the last bar of the span = play the span N times in total |
| `alternateEnding` | `[1]`, `[2]`: list of passes on which this ending is played |
| `rest` | `true` = whole-bar rest |
| `doubleBarline` | Drawing only |
| `keySignature` | `{accidentalCount, mode, transposeAs}`. On every bar of Money. No meaning for drums |

### Beat (one rhythmic slot; all notes in it sound together)

| Field | Meaning |
|---|---|
| `notes[]` | The hits in this slot. A rest is `[{rest: true}]` |
| `type` | Written note value: 1 whole, 2, 4, 8, 16, 32, 64, 128 |
| `dots` | 1 = dotted, 2 = double dotted |
| `duration` | `[num, den]` = real length as a fraction of a whole note, with dots and tuplets already applied |
| `tuplet` | N of an N-tuplet (3, 5 and 19 seen). `tupletStart` / `tupletStop` mark the bracket ends |
| `rest` | `true` = rest |
| `velocity` | Dynamic mark: `ppp, p, mp, mf, f, ff, fff`. A change mark on a beat, not a per-note loudness |
| `gradualVelocity` | `"decrescendo"` (Money fade-out, 109 beats) |
| `graceNote` | `"beforeBeat"` or `"onBeat"`. This beat is a grace note for the next beat |
| `tremolo` | `[1, 32]` = roll in 32nds. Also repeated on the note |
| `text` | `{text, width}`. Free-text note above the staff |
| `beamStart`, `beamStop` | Drawing only |

### Note

| Field | Meaning |
|---|---|
| `fret` | General MIDI percussion number |
| `string` | Staff position for drawing (36 → 3.5, 38 → 1.5, 42/46 → -0.5, 51 → 0, 44 → 4.5). Fixed per drum |
| `ghost` | `true`. Drawn in brackets |
| `accentuated` | 1 = accent, 2 = heavy accent |
| `tie` | `true` (La Grange, 6 notes on a crash/kick hit) |
| `tremolo` | Same as the beat's |
| `rest` | `true` on the placeholder note of a rest beat |

Check on timing: in all three kit tracks, the beat `duration`s of every bar add up exactly to the time signature
in effect, once grace beats are left out (0 mismatches in 398 bars).

### The specific questions

- **Swing / shuffle:** yes, `measures[0].tripletFeel: "8th"` on La Grange and on Money. Brick House has no such
  field. With the flag set, shuffled 8ths are written as plain 8ths (`duration [1,8]`); the reader must apply the swing.
  La Grange also has 13 bars with written triplets and 31 bars with 5-tuplets. Other `tripletFeel` values
  (16th, off) were not seen.
- **Tuplets:** `beat.tuplet: N`, with `tupletStart` / `tupletStop`. `duration` already has the real length:
  8th triplet `[1,12]`, 16th triplet `[1,24]`, quarter triplet `[1,6]`, 16th in a 5-tuplet `[1,20]`.
- **Ghost notes:** `note.ghost: true`. Counts: La Grange 431 (kick 286, side stick 116, snare 22), Money 7,
  Brick House 128 (kick 119, hi-hat 5, snare 4). It really means "bracketed note". On Money the transcriber uses a
  bracketed crash to mean "crash the ride" and says so in a `beat.text`.
- **Accents:** `note.accentuated: 1 | 2`. La Grange 187 (146 on ride), Brick House 108 (106 on closed hi-hat), Money 0.
- **Dynamics:** `beat.velocity` marks: 18 on La Grange, 1 on Money, 9 on Brick House. The demo song has 242.
  No two beats in a row carry the same mark there, so it reads as "from here on".
- **Grace notes / flams:** no flam flag. A grace note is its own beat with `graceNote`, placed before the main
  beat, and its `duration` does not count toward the bar. Money has 2 (snare). La Grange and Brick House have 0.
  La Grange's main cross-stick bar instead writes the quick double hit in real time inside a 5-tuplet
  (lengths 1/80, 1/10, 3/80, 1/20).
- **Hi-hat:** 42 closed (all three), 46 open (La Grange 6, Brick House 66, Money 0). 44 pedal is in none of the
  three; the demo song has 43 hits of 44. Brick House has 2 hits of **92**, drawn on the hi-hat line. 92 is outside
  General MIDI (35 to 81). Probably a half-open hi-hat. Not verified.
- **Repeats:** La Grange and Money have no repeat fields; every bar is written out. Brick House has 3 repeated
  spans: bars 22–25 with endings (`alternateEnding [1]` on bar 24, `[2]` on bar 26), bars 40–43 the same way, and
  bars 62–69 played twice. 82 written bars become 94 played bars. Assumption (not verified): an ending bracket runs
  from its marked bar to the repeat-end bar.
- **Sections:** `measure.marker.text`. 8 markers on La Grange, 16 on Money, 10 on Brick House. Brick House also
  repeats section names in `beat.text`.
- **Tempo:** `automations.tempo[]` holds bar index and BPM. La Grange 1 point (162), Brick House 1 (108),
  Money 11 points (119 up to 140, back to 128). The `position` inside the bar was always 0.
- **Time signature (Money):** `signature` sits on 16 bars, each a change: 7/4, 2/4, 7/4, 4/4, 6/4, 7/4, 4/4, 6/4,
  7/4, 4/4, 6/4, 4/4, 7/4, 4/4, 6/4, 4/4. Bars per signature: 7/4 57, 4/4 100, 6/4 4, 2/4 1. The October note said every measure
  has a `signature`; that is not so.

## 3. Sizes

| | La Grange | Money | Brick House |
|---|---|---|---|
| JSON bytes | 140,841 | 117,962 | 71,983 |
| Bytes on the wire (gzip) | 2,835 | 2,707 | 1,738 |
| Measures written | 154 | 162 | 82 |
| Measures played (repeats expanded) | 154 | 162 | 94 |
| Distinct measures: hits + ghost + accent + grace + roll | 56 | 70 | 43 |
| Distinct measures: hits only | 44 | 69 | 37 |
| Distinct measures: every field except beams | 57 | 72 | 44 |
| Bars that appear only once | 42 | 56 | 29 |
| Whole-rest bars | 0 | 7 | 0 |
| Beats (slots) | 1,397 | 1,096 | 737 |
| Hits written | 2,122 | 1,762 | 1,137 (1,305 played) |
| Written note values (`type`) | 2, 4, 8, 16, 32, 64 | 1, 2, 4, 8 (32 and 128 on grace beats only) | 2, 4, 8, 16 |
| Real length denominators | 2, 4, 8, 10, 12, 20, 24, 38, 76, 80 | 1, 2, 4, 6, 8, 12 | 4, 8, 16 |
| Tuplets | 3, 5, 19 | 3 | none |

GM numbers with written hit counts:

- **La Grange:** 51 ride 741 · 36 kick 565 · 37 side stick 349 · 38 snare 275 · 42 closed hi-hat 131 ·
  43 high floor tom 16 · 41 low floor tom 14 · 45 low tom 9 · 49 crash 8 · 57 crash 2 8 · 46 open hi-hat 6
- **Money:** 36 kick 590 · 38 snare 395 · 51 ride 336 · 42 closed hi-hat 192 · 49 crash 57 · 47 low-mid tom 56 ·
  41 low floor tom 40 · 57 crash 2 35 · 43 high floor tom 28 · 45 low tom 17 · 48 hi-mid tom 16
- **Brick House:** 42 closed hi-hat 508 · 36 kick 300 · 38 snare 193 · 46 open hi-hat 66 · 41 low floor tom 14 ·
  37 side stick 12 · 47 low-mid tom 12 · 49 crash 10 · 48 hi-mid tom 7 · 50 high tom 6 · 57 crash 2 5 ·
  45 low tom 2 · 92 (non-GM) 2

## 4. Rough size as text grids, repeats folded

How it was counted: one grid per distinct bar (the "hits + ghost + accent + grace + roll" level). 16 cells per 4/4
bar, so a 7/4 bar is 28 cells and a 6/4 bar is 24. "With overhead" adds 5 characters per row (label, two bar lines,
line break), a 10-character header per bar, and one order line that lists the bars with repeat counts.

| | La Grange | Money | Brick House |
|---|---|---|---|
| Distinct bars | 56 | 70 | 43 |
| Drums used in the song | 11 | 11 | 13 |
| Average drums per distinct bar | 3.1 | 3.7 | 4.2 |
| A. Rows = drums used in that bar, cells only | 2,816 | 4,904 | 2,912 |
| A. With overhead | ~4,500 | ~7,300 | ~4,500 |
| B. Rows = every drum in the song, cells only | 9,856 | 14,300 | 8,944 |
| B. With overhead | ~13,700 | ~19,200 | ~12,400 |
| Order line alone | 233 chars, 75 runs | 342 chars, 109 runs | 237 chars, 91 runs |
| For scale: A with overhead, nothing folded | ~10,400 | ~16,700 | ~9,000 |

Limits of a 16-cell grid:

| | La Grange | Money | Brick House |
|---|---|---|---|
| Distinct bars that fit 16 cells per 4/4 | 40 of 56 | 50 of 70 | 43 of 43 |
| Played bars covered by those | 111 of 154 | 140 of 162 | 94 of 94 |
| What the rest need | 12 or 24 cells (10 bars), 5-tuplet grids of 20 or 80 (4 bars), 120 (1), 456 (1, the 19-tuplet fill) | 12 cells (7 bars), 24 cells (13 bars) | n/a |

- La Grange's second most played bar (27 plays) is one of the 5-tuplet bars. It cannot be shown exactly on a 16th
  or a triplet grid.
- With triplet bars widened to 12, 24 or 48 cells, total A with overhead becomes about 5,100 (La Grange) and
  about 7,600 (Money).
- The 40 La Grange bars that "fit" are straight 8ths that rely on `tripletFeel`. A grid needs the swing flag
  beside it or the shuffle is lost.

## Not verified

- Whether the CDN enforces the token's time part, and whether the old path without a token still works.
- Meaning of drum number 92 (Brick House) and 82 / 83 (Money sound effects part).
- How Songsterr's own player spans an ending bracket (the 94-bar count rests on that).
- `tripletFeel` values other than `"8th"`, and any way to switch swing off mid-song.
- `automations.gradualTempo` and the `linear` key on tempo points.
- Fields that only show up in other songs. Six drum parts were read.
