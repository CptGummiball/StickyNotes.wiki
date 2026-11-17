# Configuration

Both files are plain `key = value` text with a comment above every option. A missing file is created
with the defaults; a wrong value is reported in the log and replaced by its default (valid values are
kept).

## Server

`config/stickynotes-server.properties` – on a dedicated server and in singleplayer worlds. Reload with
`/stickynotes reload` or a restart.

| Option | Default | Range | Meaning |
|---|---|---|---|
| `maxCharsPerLine` | 32 | 8–64 | characters (Unicode code points) per line; long lines wrap |
| `maxLines` | 8 | 1–16 | lines per note after wrapping |
| `maxNotesPerFace` | 4 | 1–4 | notes on one block face |
| `allowEditingOpenNotes` | true | true/false | other players may edit unlocked notes |
| `allowRemovingOthersNotes` | false | true/false | other players may remove notes they do not own |
| `adminRemoval` | true | true/false | operators (permission level 2) may remove any note and use the clean-up commands |
| `maxInteractionDistance` | 6.0 | 2–16 | reach for every note action in blocks; the player's own block reach + 1 also applies, the smaller wins |
| `maxNotesPerChunk` | 256 | 0–4096 | notes in one chunk, 0 = no limit |
| `editsPerSecond` | 5 | 1–50 | note requests per player and second on average (short bursts of twice as many are fine) |

Clients receive the text limits from the server, so the editor always follows the server's rules. Notes
written under more generous limits stay as they are; they can be edited again within the new limits.

## Client

`config/stickynotes-client.properties` – read at game start.

| Option | Default | Meaning |
|---|---|---|
| `textRenderDistance` | 16.0 | text on notes is drawn up to this distance (2–64 blocks) |
| `showLockIcon` | true | small padlock on locked notes in the world |
| `animations` | true | fade-in, hover, lock switch and save feedback in the editor; `false` = none |
| `guiScale` | auto | editor size: `auto`, `small`, `normal`, `large`; it always shrinks to fit the window |
| `optimizeSmallNotes` | true | text that would be smaller than about 2.5 pixels on screen is replaced by faint lines (faster, easier on the eyes) |
