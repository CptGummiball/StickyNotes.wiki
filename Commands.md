# Commands

`/stickynotes` is for **operators** (permission level 2) and the server console. It only looks at loaded
chunks and never loads chunks. The radius is in blocks around you (at most 256).

| Command | What it does |
|---|---|
| `/stickynotes info` | number of loaded notes and chunks with notes in your dimension |
| `/stickynotes list <radius>` | notes near you, nearest first (position, face, owner, lock, first words); at most 20 lines |
| `/stickynotes removeorphans <radius>` | removes notes whose owner is unknown to this server (never joined, not in the user cache) and not online |
| `/stickynotes removeowner <name or uuid> <radius>` | removes all notes of one player |
| `/stickynotes reload` | reads `config/stickynotes-server.properties` again and sends the new text limits to all players |

The remove commands delete notes **without** dropping items – they are clean-up tools. Every removal is
written to the server log with the name of whoever ran the command.

To remove a single note by hand, an operator can Shift + left-click it (server setting `adminRemoval`).
