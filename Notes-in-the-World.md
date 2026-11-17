# Notes in the World

## Storage

Notes are stored together with the **chunk** of the block they stick to. They load and unload with that
chunk and survive restarts of the world and the server like any block. A chunk that is deleted or
regenerated takes its notes with it.

## When the surface goes away

A note needs the surface it sticks to. It **drops as an item** – with text, colour, owner and lock
state – when

* its block is broken (by a player, an explosion, a command …),
* a block is placed in front of it and covers it,
* its block changes shape so the surface is gone, for example a **door or trapdoor is opened**,
* its block is pushed away by a **piston**.

Notes do not move with doors or pistons. There are never floating notes without a block.

## Chunks, dimensions, distance

* Notes appear as soon as their chunk is visible to you and disappear when it unloads; nothing is lost.
* After a dimension change you only see the notes of the dimension you are in.
* From afar notes are coloured paper squares. Text is drawn up to 16 blocks away (client setting
  `textRenderDistance`) and only while the letters are large enough to read; farther away a written note
  shows a few faint lines instead.

![Many notes](images/many_notes.png)

## Creative mode

Placing a note in creative mode uses no item. Removing a note still gives the item back, so its text is
never lost.

## Players without the mod

Players without Sticky Notes on their client see no notes and cannot interact with them. Install the mod
on every client that should use notes.
