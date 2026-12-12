# track-describer

[Русская версия](README_RU.md)

An [Agent Skill](https://opencode.ai/docs/skills/) that tidies a messy music library for portable players. It fixes tags, embeds album covers into every track, merges albums that were split into parts, renames and sorts everything into a clean folder structure, and removes the leftovers. Whenever something is ambiguous, it asks you instead of guessing.

> **Status: experimental.** The skill moves, renames and (after your confirmation) deletes files. It makes a backup and shows a plan first, but please try it on a **copy** of a few albums before pointing it at your whole library.

## What it does

- **Checks covers first.** Before changing anything, it lists the albums that have no cover and tells you which folder to put an image into.
- **Fills in tags** from file and folder names: artist, title, album, album artist, track number, year, comment and (if missing) length.
- **Finds the track number** in the file name when the tags don't have one, and the **release year** in folder names like `[2026-05-15] Drake - ICEMAN`, `2011-Take Care` or `Daughter - Stereo Mind Game (2023)`.
- **Embeds the cover** into every track of the album. Cover files can have any name (`cover`, `folder`, the album title, ...); the skill figures out which image is the front cover.
- **Merges split albums** (`Album (Part 1)` / `Album (Part 2)`, `CD1` / `CD2`, ...) into one folder and continues the numbering: if part 1 ends at track 9, track 1 of part 2 becomes 10.
- **Renames and moves** everything into a flat, predictable layout (see below).
- **Cleans up**: removes cover image files (once the cover is embedded), `cue`, `log`, `pdf`, `nfo`, `Thumbs.db`, empty folders and other junk, so only album folders with songs remain.
- **Asks** when a name, album, year or cover is unclear, in small batches with ready-made options.
- **Reports** at the end which albums still have no cover, and why.
- **Safe to re-run.** Tracks that are already finished are skipped and not touched.

## Resulting layout

```
Music/
├── Daft Punk - Discovery/
│   ├── 01 Daft Punk - One More Time.mp3
│   ├── 02 Daft Punk - Aerodynamic.mp3
│   └── ...
└── Radiohead - OK Computer/
    ├── 01 Radiohead - Airbag.flac
    └── ...
```

- Folder: `<album artist> - <album>`, always one flat level under the library root.
- File: `<NN> <track artist> - <title>.<ext>` with the track number zero-padded to two digits.
- Everything else (disc number, year, genre, comment, cover) lives in the tags.
- Compilations use `Various Artists` as the album artist.

## Requirements

- An agent that supports Agent Skills, for example [OpenCode](https://opencode.ai) (also works with other compatible agents such as Claude Code).
- Python 3 with [`mutagen`](https://pypi.org/project/mutagen/) and [`Pillow`](https://pypi.org/project/Pillow/). The agent can install them for you.
- `ffprobe` (part of FFmpeg) is recommended for measuring the length of some VBR mp3 files.
- A reasonably capable model. The skill is a long, detailed spec; weaker models may skip steps, so watch the first runs.

Supported audio formats: mp3, flac, m4a, ogg, opus (wma and wav are scanned, but have limited tag support).

## Installation

With the [`skills`](https://skills.sh) CLI:

```bash
# install for OpenCode, globally
npx skills add <your-github-username>/track-describer -a opencode -g
```

Or manually: copy the `skills/track-describer` folder into one of these places and restart your agent.

| Scope | OpenCode path |
| --- | --- |
| All projects | `~/.config/opencode/skills/track-describer/SKILL.md` |
| One project | `.opencode/skills/track-describer/SKILL.md` |

The folder name must match the `name` field in the `SKILL.md` header (`track-describer`).

To check that the agent sees it, ask: *"Which skills do you have available?"*

## Usage

Start your agent in a terminal and ask for the skill by name:

```
Use the track-describer skill on ~/Music/test-copy.
Write one script instead of reading files one by one, and keep the output short.
Only build the plan first, don't change anything.
```

What happens next:

1. **Cover pre-check.** You get a list of albums that need a cover from you, with the folder path for each. Add the images (any `jpg` or `png`, any name), then say so, or continue without them.
2. **Questions** about the settings (file system of your player, maximum cover size) and about any ambiguous track, album, year or cover.
3. **Plan.** A summary with before/after examples. Nothing is changed until you approve it.
4. **Apply.** Backup, tags, covers, renaming and moving.
5. **Verify.** Every moved file is re-read and checked.
6. **Cleanup.** You see the list of leftovers and choose: move them to a `_leftovers` folder outside the library (safer), or delete them permanently.
7. **Report** with counts and the list of albums without a cover.

Other useful requests:

```
Run track-describer again on ~/Music, process only new files.
Undo the last track-describer run.
```

## Safety

- Nothing is written, moved or deleted before you approve the plan.
- A new backup of old paths and old tag values is created for every run that changes something.
- Audio files are never deleted and never re-encoded. Existing comments, lengths and embedded covers are not overwritten without your approval.
- Cover images are deleted only after the cover is verified inside **every** track of the album.
- Deleted files cannot be restored from the backup. Choose the `_leftovers` option while you are still testing.
- Consider setting your agent's permissions so that shell commands ask for confirmation.

## Where the data lives

Next to the library root (not inside it) the skill creates a `track-describer-data` folder with:

- `plan.csv`: the plan of the current run,
- `backup-<timestamp>.json`: one backup per run,
- `decisions.json`: your earlier answers, so it doesn't ask the same question twice.

## Re-running

The skill is idempotent. Run it again after adding new albums: finished tracks are skipped without being rewritten, and the cover pre-check and the "albums without a cover" report are given again every time. If a new part of an already organized album shows up later, its numbering continues after the highest track number in the existing folder.

## Limitations

- Years are taken only from tags and folder names. The skill never looks anything up online and never guesses a year or a genre.
- Length is written only if it is missing: `TLEN` for mp3, a `LENGTH` comment for flac, ogg and opus. Other formats store the duration in the file header, so there is nothing to write.
- Tag-writing details (ID3v2.3 with UTF-16, covers in different containers) are implemented by the agent from the instructions, so edge cases are possible. Report them in an issue.

## Contributing

Issues and pull requests are welcome. Examples of odd file and folder names that confuse the skill are especially useful.

## License

[MIT](LICENSE)
