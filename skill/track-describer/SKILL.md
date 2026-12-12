---
name: track-describer
description: Organize a music library for portable players. Recursively scans a music folder of any depth, writes correct tags (artist, title, album, track number, year, comment) from file names, embeds the album cover found in the folder into every track of the album (cover files are named inconsistently, e.g. cover, folder, or the album title), renames and moves everything into "<album artist> - <album>/<track_no> <artist> - <title>.ext" (track number zero-padded to two digits in the file name), and removes all leftover files and folders so that only album folders with songs remain. First checks which albums have no cover and tells the user where to put one before changing anything. Asks the user whenever a name, album or cover is ambiguous, and reports albums that have no cover at the end. Idempotent, so it is safe to run repeatedly and skips finished tracks. Use whenever the user wants to fix, fill in, normalize, sort or restructure tracks, albums, tags or covers, or prepare a library for an mp3 player, even if they don't say "skill" or "tags".
---

# Track Describer

Turn a messy music library into a clean one: correct tags, cover art inside every
track, and a predictable folder and file layout. Stop and ask the user whenever the
data does not give a clear answer. Talk to the user in the language they write in.

## Target layout

```
<library root>/
  <album artist> - <album>/
    <track_no> <track artist> - <title>.<ext>
```

- One flat level of album folders directly under the library root, regardless of how
  deep the tracks were before. Confirm with the user once at the start that they want
  it flat.
- Everything that is not in the names (disc number, year, genre, album
  artist, cover, comment) lives in the tags, not in file names. The track number
  lives in the tags **and** in the file name (see the numbering rule below).
- **Numbering in file names.** Every track file starts with its track number from
  the tag (renumbered for merged albums), zero-padded to two digits, followed by a
  space: `01 Arctic Monkeys - Arabella.flac`. Single-file albums get `01` too. If an
  album has more than 99 tracks, pad to the width of the largest number. The number
  prefix is part of the target path used for skip checks and collision checks.
- An album that is split into several parts (folders) is merged into one folder, and
  its track numbers run continuously across the parts (see step 4a). If the parts are
  real discs (`CD1`, `Disc 2`), treat them the same way and also keep the disc number
  in the tag; ask the user once at the start if they prefer to restart numbering
  per disc instead.
- **Final result: the library root contains only album folders, and each album folder
  contains only audio files.** Everything else (cover image files, cue, log, pdf, nfo,
  txt, `Thumbs.db`, `.DS_Store`, empty folders) is removed in the cleanup step.
- Compilations use `Various Artists` as album artist (ask if unsure).
- `feat.` and version info (remix, live, acoustic) stay in the title:
  `Artist - Title (feat. X)`. Ask the user once if they prefer another convention.

## Principles

- **Never guess.** Use only the file name, folder names, existing tags and image
  files. No web lookups unless the user explicitly allows them.
- **Ask when unsure.** A wrong tag, cover or folder is worse than an untouched file.
- **Dry run first.** Nothing is written, renamed or moved until the user approves
  the plan.
- **Reversible.** Back everything up before applying (step 8).
- **Idempotent.** Running the skill again on the same library must change nothing that
  is already correct (see "State folder and re-runs").
- **Save before you strip.** The track number, disc number, the year found in an old
  folder name and any other info that the new file and folder names drop must be
  written to the tags first.
- Do not re-encode audio. Never delete an audio file.
- Deleting anything else happens only in the cleanup step (step 10), after a
  separate approval and only after the results have been verified.

## State folder and re-runs

**State folder.** Keep the plan, backups and the user's earlier answers in a folder
called `track-describer-data` **next to** the library root (same parent folder), never
inside it, so the library root stays clean and cleanup never touches it. If the parent
is not writable, ask the user for another location outside the root. It holds:
- `plan.csv`: regenerated on every run,
- `backup-<timestamp>.json`: one file per run that changes something; never overwrite
  or merge earlier backups,
- `decisions.json`: the user's answers and rules from step 7, keyed by the file or
  album. Reuse them on later runs instead of asking again; ask again only if the file
  or its tags changed since the answer.

**Idempotency rules.** The user may run the skill many times on the same library:
- A track is `skip` when all of this is true: artist, title, album, album artist,
  track number and total, comment, length and year are present and correct (a year
  that cannot be found anywhere counts as nothing to do); a front cover is
  embedded; the file is already at its target path (which includes the
  zero-padded number prefix — a file whose name lacks the `NN ` prefix is never
  `skip`). Do not open `skip` files for
  writing (their modification time must not change) and do not put them in a backup.
- An album whose tracks are all `skip` is left alone and is not asked about again.
- An existing comment is never overwritten. Existing embedded art is never replaced
  without approval. An existing length value is never changed.
- Renumbering (step 4a) applies only when tracks come from different source
  folders. Tracks that already sit together in one folder keep their numbers, even if
  their disc tags differ, so a merged album is never shifted a second time.
- If a new part of an album is added later to an already organized library, the
  existing album folder counts as the earlier part, and the new tracks continue after
  its highest track number (step 4a).
- Only new or changed files are processed. If nothing needs doing, say so in one
  sentence: write nothing, create no backup. The cover pre-check (step 3a) still runs
  first, cleanup (step 10) is still offered if leftovers exist, and the missing-cover
  report (step 11) is still given.

## Workflow

### 1. Scope and settings
Ask only for the library root and start right away with the read-only steps 2, 3 and 3a.
Ask the settings below once, in a single message, together with the pre-check result
of step 3a:
- target file system of the player or card (FAT32 and exFAT forbid `\ / : * ? " < > |`
  and trailing dots or spaces; default to the strictest rules),
- maximum cover size the player handles (default: baseline JPEG, up to 600x600 px),
- whether real discs (`CD1`, `CD2`) should also get continuous numbering (default: yes).

### 2. Inventory (recursive)
Walk the whole tree at any depth. Collect every audio file (mp3, flac, m4a, ogg, opus,
wma, wav) and every image file (jpg, jpeg, png, webp, bmp). Read tags with mutagen
(preferred), else ffprobe or exiftool; if none exist, offer `pip install mutagen`.
Tell the user the number of tracks and folders found.

### 3. Group tracks into albums
An album is a set of tracks that belong together, not necessarily one folder:
- **Split albums.** Parts of one album can sit in different folders, at any depth and
  even far apart: `Album (Part 1)` and `Album (Part 2)`, `Album pt.2`, `CD1`/`CD2`,
  `Disc 2`, `Album` and `Album (2)`. Treat folders as parts of one album when the
  album and album artist tags match (ignoring case and punctuation), or when the
  folder names are equal after removing a part marker. Order the parts by the part
  number in the folder name, else by the disc number tag. If the evidence is only
  the folder name (tags missing or different), or the order is unclear, mark the
  album `ask-merge`.
- A folder with tracks from several albums (by album tag) is split by album tag.
- Tracks without album tag take the album from the folder name; if that is unclear,
  ask.
- Pick the album artist from the tag, else the folder name, else the most common track
  artist. If tracks disagree, ask (it may be a compilation).

### 3a. Cover pre-check (read-only, first deliverable)
Before parsing names, planning, or changing anything, find out which albums have no
cover and ask the user to supply them. This step reads files and writes nothing.

For every album from step 3, apply the detection rules of step 5 (candidate ranking,
ignored names, embedded art counts as a cover) and sort the albums into three groups:

- **Has a cover:** a usable folder image, or a front cover already embedded in every
  track. Not listed.
- **Needs a cover from the user:** no image in the album folder or its parts, or only
  unusable ones (back, booklet or scan only, corrupt, unsupported format, far too
  small), and no embedded art.
- **Needs a choice:** several image candidates with no clear winner. These are not
  downloads: mention them in one line and ask about them later in step 7 (or the user
  can delete the extra images now).

Send the user a message that starts with the "needs a cover from the user" list, one
line per album with the **current folder path** where the image should be put (for an
album split into parts, the first part's folder; say which) and a short reason, grouped
by parent folder when there are many. Add the album's artist and title as found in
tags or folder name, so the user knows what to search for. For more than about 30
albums also save the list to `cover-precheck.txt` in the state folder. Say that any
common image file will do (jpg or png, name does not matter, ideally square and not
much larger than the cover size limit) and that the skill will scan again before it
starts.

Then **stop and wait**. The user can reply:
- that the covers are added: scan again (repeat the detection) and show what is still
  missing; ask once more,
- to continue without them: go on; those albums are listed in the final report
  (step 11) and their `cover_problem` is set,
- to skip those albums entirely: leave them untouched in every later step.

If every album has a cover, say so in one sentence and go on without waiting.

### 4. Parse tracks
Strip the extension, underscores and site watermarks. Split on ` - ` into artist and
title, after taking the track number out (below).

**Track numbers.** Many files have no track number in the tags. Take it from the tag
first (parse `3/12` into number 3 and total 12). If the tag has none, look in the file
name for a prefix like `01 - `, `01. `, `01_`, `01) `, `[01] `, `(01) ` or `01-`:
- Accept it only if most files of the same album share that pattern and the number is
  plausible for the album (1 up to the track count plus gaps). Write it to the tag and
  remove it from the title.
- Ask when a single file has a number prefix the others lack, when the number may be
  part of the title (`99 Luftballons`, `1979`, `7 Rings`, `21 Guns`), when there are
  several number candidates, or when the number is out of range.
- If neither tags nor name give a number, ask. Never number tracks by their sort order
  unless the user tells you to.
- If the tag number and the name number differ (tag 5, name 07), ask.

### 4a. Merge parts and renumber
For an album with several parts, build one continuous track list in part order:

1. Take the track numbers from tags, else from the file name prefix. Within a part keep
   the existing order and gaps.
2. Part 1 keeps its numbers. Let `N` be the highest track number in part 1.
3. Part 2: if its lowest number is greater than `N`, it already continues the
   numbering, so leave it. Otherwise shift every number by
   `offset = N - lowest + 1`. Example: part 1 ends at 9 and part 2 starts at 1, so
   part 2's tracks 1, 2, 3 become 10, 11, 12.
4. Part 3 and later: the same rule, using the highest number after the previous part
   has been processed.
5. Set the total track count tag to the number of tracks in the merged album.

Mark the album `ask` when:
- a part has tracks without any number,
- the numbers inside a part repeat (the part may itself be mixed up),
- part 1 has gaps in its numbering (for example 1-9 and 11), because the next part
  would then start after the highest number and the user may want otherwise,
- two parts would give the same new file name, or the same title appears twice,
- the parts have different album artists.

Always list merged albums in the plan with the old and new numbers, so the user can
see what was shifted.

### 4b. Find the release year
Only for tracks whose year tag is missing or empty. An existing year tag is never
changed. Look for the year in this order and stop at the first confident result:

1. Other tracks of the same album that already have a year tag (use it for the
   tracks that lack one, if those tags agree).
2. The name of the album folder (any part folder of a merged album), then its parent
   folders up to, but not including, the library root. The nearest folder wins.

Recognize four-digit years from 1900 up to next year, standing on their own (not part
of a longer number or a word), in shapes like:
`[2026-05-15] Drake - ICEMAN`, `[2026] Album`, `2011-Take Care`, `2011 - Album`,
`2011. Album`, `2011_Album`, `Daughter - Stereo Mind Game (2023)`, `Album {2023}`,
`Album - 2023`, `2023.05.15 - Album`. From a full date take only the year.

Treat the number as part of the title, and do not extract it, when it is the whole
album name or sits inside the title without brackets or a separator, for example
`1989`, `2001`, `1999 Tour`. Ask the user when:
- the shape is not clearly a year marker (see the previous line),
- several different years appear in the folder names of one album,
- the year sits next to words like remaster, remastered, reissue, deluxe, anniversary
  or edition, because it may be the reissue year and not the release year,
- the years found for the parts of a merged album differ.

If nothing is found, leave the year empty. Never guess a year from memory, from the
artist, or from the file dates. Write the year in the format's standard date field
(ID3 `TYER` when using ID3v2.3, `DATE` for flac, ogg and opus, `©day` for m4a); a full
date in the folder name is reduced to the year.

### 5. Find the cover for each album
Run the detection again now, since the user may have added images after step 3a.
Cover files are named inconsistently, so do not rely on a fixed name. For each
album, look in all of its part folders first, then in the parent folder, but never in a folder
that holds other albums. Rank candidates:
1. Names like `cover`, `folder`, `front`, `album`, `albumart`, `artwork`, `thumb`.
2. A file whose name matches the album title (ignore case, punctuation, underscores).
3. The only image in the folder.

Ignore names like `back`, `rear`, `cd`, `disc`, `booklet`, `inlay`, `tray`, `scan`.
Prefer the largest roughly square image. For a merged album, collect candidates from all parts and
embed one cover in every track of the merged album. If two or more candidates remain
with no clear winner, or there is no image at all, mark the album as `ask-cover`. Embedded art counts as a cover: an album is without a cover only if it has no
usable folder image **and** its tracks have no embedded front cover. If every track
already has the same front cover, there is nothing to do. If only some tracks have one
and there is no folder image, copy that embedded image into the tracks that lack it
(if the embedded images differ, ask which to use).
Whenever an album cannot get a cover, for any reason, write the reason into the
`cover_problem` column of the plan right away; step 11 reports it.

### 6. Classify and plan
Write `plan.csv` in the state folder with columns:
`old_path, new_path, album_artist, album, track_artist, title, old_track_no, track_no,
track_total, disc_no, part, year, comment, length_new, cover_file, cover_problem, status`. Set `status`:
- `ok`: one obvious reading, no conflicts.
- `skip`: already complete, as defined in "State folder and re-runs".
- `ask`: any case below.

Comment format (unless the user says otherwise): one short line, e.g.
`Africa by Toto`, `Paranoid Android by Radiohead (live)`. Show one or two examples
and ask if they want another format.

**Always `ask` when:**
- No separator, or more than one ` - ` in a name, so the split is unclear.
- Artist and title could be swapped.
- Hyphen inside a possible artist name (AC-DC, Jay-Z, a-ha, Wu-Tang).
- Existing tags contradict the file or folder name.
- Remix, cover, live, demo or feat. markers where the main artist is unclear.
- Names like `Track 05`, `Unknown`, `audio_2023...`.
- Non-Latin names or transliteration where the spelling is uncertain.
- Two tracks of one album would get the same new file name, or the target folder or
  file already exists.
- The album artist, album title, part order or merge is unclear (steps 3 and 4a).
- The year is unclear (step 4b).
- The cover is unclear (step 5).

### 7. Ask the user
Show only `ask` items, in batches of 5 to 10, grouped by album. For each item show the
current path and tags and 1 to 2 candidate readings as numbered options, plus "other"
and "skip". Use the question tool if the harness has one, otherwise plain text. For a
cover question, list the candidate files with their sizes. When the user states a rule
("in this folder artist is second", "always use folder.jpg"), say that you will apply
it to the whole batch or album and do so. Update the CSV with the answers.

### 8. Approve, back up, apply
Show a summary: counts of `ok`, resolved, skipped, albums, covers found and missing
(naming the albums that will end up without a cover and why),
folders to be created, plus 5 random before/after examples including old and new
path. Wait for explicit approval, then:

1. **Backup** to a new `backup-<timestamp>.json` in the state folder: for every file
   that will change, the old path and all old values of the tag fields that will
   change. Never overwrite an earlier backup.
2. **Tags**: write only changed fields. For mp3 use ID3v2.3 with UTF-16 text for the
   widest player compatibility. Fields: artist, title, album, albumartist,
   tracknumber (renumbered for merged albums), tracktotal, discnumber, year (step 4b), comment. Keep genre and any other existing
   tags untouched; never invent a genre.
   **Length.** If the length is missing, empty or zero, take it from the audio itself
   (the real duration of the stream); if a value is present, leave it alone even when
   it differs. mp3: `TLEN` in milliseconds from the stream length (mutagen
   `info.length`); for VBR files without an Xing/Info header that value is only an
   estimate, so measure with `ffprobe -v error -show_entries format=duration -of
   csv=p=0` instead. flac, ogg, opus: a `LENGTH` comment in whole seconds. m4a, wav,
   wma and other formats keep the duration in the stream or container header and have
   no length tag: nothing to write.
3. **Cover**: resize with Pillow if the image is larger than the limit (save as
   baseline JPEG), then embed as front cover in every track of the album: mp3 `APIC`
   type 3, flac `Picture`, m4a `covr`, ogg/opus `METADATA_BLOCK_PICTURE`. Replace
   existing embedded art only if the user approved it. Do not modify the original
   image file.
4. **Layout**: create the album folders, sanitize names for the target file system,
   shorten names that would exceed 255 characters, then move and rename the files.
   Check for collisions before moving anything; never overwrite.
5. Leave everything that is not an audio file where it is for now. It is dealt with in
   step 10.

### 9. Verify
Re-read every moved file, not just a sample: tags present, track number present,
length present, year present (where one was found), cover embedded (where one was planned), new path correct. For merged albums also check that the track numbers
are unique and continuous across the former parts and that the total matches. Report how many files were retagged, got a cover, moved,
skipped, and which albums remain without a cover. Fix or report any failure before
going on.

### 10. Cleanup (deletes files, cannot be undone by the backup)
Goal: only album folders with songs remain. Build the list of everything to remove:
- Image files, in every part folder of the album, whose album had its cover verified as embedded in **every** track in
  step 9. Never remove images of albums marked `ask-cover`, with failed or partial
  embedding, or with no embedded cover.
- All other non-audio files: cue, log, m3u, pdf, nfo, txt, url, `Thumbs.db`,
  `.DS_Store`, and so on.
- Folders that are empty after the above, at any depth.

**Never remove** audio files, including ones the skill skipped, could not parse, or
found in formats it does not handle (ape, wv, dsf and similar): list them and ask what
to do. The same goes for any file that is not in the categories above or that the user
has not seen in the list.

Show the list grouped by type with counts, three example paths per group and the total
size. Say plainly that deleted files cannot be restored from the backup. Offer the safer
choice of moving them into a `_leftovers` folder **outside** the library root, which
the user can delete after checking the result on the player. Delete permanently only
after an explicit "yes, delete". Afterwards confirm that every folder under the root is
an album folder and contains only audio files.

### 11. Report
The final message to the user must contain:
1. Counts: files retagged, renumbered, given a length, given a year, given a cover, moved, skipped
   as already complete, and deleted or moved to `_leftovers`.
2. **Albums without a cover.** A mandatory, clearly separated section with a heading
   such as "Albums without a cover". Build it from the `cover_problem` column of the
   plan and from a final re-read of the files, not from memory. One line per album
   in the form `<album artist> - <album>` (the new folder name), with the reason in
   a few words. Include every album that has no cover in its tracks after the run, for
   any reason, for example:
   - there was no image in the album folder or its parts,
   - only unusable images were found (back, booklet or scan only, corrupt, unreadable,
     unsupported format, far too small),
   - several candidates and the user chose none or skipped the question,
   - the cover could not be written to some or all tracks (read-only file, format
     problem, error message),
   - the album was not processed for another reason (skipped by the user, files
     locked, unresolved question).
   If only some tracks of an album got the cover, list the album and say which tracks
   lack it. List albums that were skipped as already done and still have no cover, so
   the section appears on every run. If every album has a cover, say so in one
   sentence. Never leave this section out, even when the run changed nothing or was
   stopped early.
3. Anything left for the user to decide (skipped questions, audio files that were not
   handled).
4. The location of the state folder, the plan and the latest backup.

## Restoring
If asked to undo: read the latest `backup-<timestamp>.json` in the state folder (or
the one the user names; undo several runs newest first), move files back to their old
paths and write the old tag values back, including the old track numbers and totals (fields
that were empty are removed). Embedded
covers added by this skill are removed unless they existed before. Files deleted in
step 10 are not restored by this; they come back only if they were moved to
`_leftovers`. Say so if the user asks to undo after a permanent deletion.