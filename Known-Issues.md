# Known Issues

Limits of version 1.0 that are known and intended for now:

* **Pistons and doors:** notes do not move with pushed blocks or swinging doors. When their surface is
  gone they drop as an item.
* **World editors:** changes made through normal block updates are handled like any other change. Tools
  that write chunk data directly are noticed only when the chunk loads again; deleted or regenerated
  chunks take their notes with them.
* **Moving a world between Fabric and NeoForge** does not keep its notes (the loaders store chunk data
  in different places).
* **Permissions:** there is no integration with permission plugins; admin rights are operator rights
  (permission level 2).
* **Players without the mod** see no notes.
* **Minecraft 1.21.1:** the item looks like the flat paper sprite in every view (1.21.1 has no per-view
  item models); on newer versions the hands show a small 3D paper.
* **Minecraft 1.21.11:** notes are culled by distance and viewing side only, not by the camera's field of
  view (the game gives no frustum at that point). This costs a little performance with very many notes.

Found something else? Please [report a bug](https://github.com/CptGummiball/StickyNotes/issues/new/choose).
