# Crafting and Colours

All recipes are **shapeless**: the items can go anywhere in the crafting grid. The pictures are taken
in a real crafting table of the game.

## Sticky Notes

1 Paper + 1 Slime Ball → **4 yellow Sticky Notes**

![Paper + Slime Ball](images/recipes/sticky_note.png)

## Dyeing

1 Sticky Note + 1 dye → 1 note in that dye's paper colour. Example: red.

![Note + Red Dye](images/recipes/note_dye_single.png)

## Mixing

1 Sticky Note + 2 dyes → 1 note in the mixed colour. The order and position of the dyes never matter.
Example: yellow + blue = green.

![Note + Yellow Dye + Blue Dye](images/recipes/note_dye_mix.png)

Dyeing keeps the text, owner and lock state of a written note – only the colour changes. More than two
dyes do not match.

## The 16 colours

Each dye has its own soft paper shade (a little lighter than the dye itself, like real sticky notes):

<!-- colours:start -->
| | Dye | Paper colour |
|---|---|---|
| ![White](images/colours/white.png) | White Dye | `#F6F3EA` |
| ![Orange](images/colours/orange.png) | Orange Dye | `#FFC27A` |
| ![Magenta](images/colours/magenta.png) | Magenta Dye | `#F29AD9` |
| ![Light Blue](images/colours/light_blue.png) | Light Blue Dye | `#A9D8F6` |
| ![Yellow](images/colours/yellow.png) | Yellow Dye | `#FFF07A` |
| ![Lime](images/colours/lime.png) | Lime Dye | `#C6EC8B` |
| ![Pink](images/colours/pink.png) | Pink Dye | `#FBB8CB` |
| ![Gray](images/colours/gray.png) | Gray Dye | `#9C9C9C` |
| ![Light Gray](images/colours/light_gray.png) | Light Gray Dye | `#D5D5D0` |
| ![Cyan](images/colours/cyan.png) | Cyan Dye | `#8EDCD8` |
| ![Purple](images/colours/purple.png) | Purple Dye | `#C6A4EA` |
| ![Blue](images/colours/blue.png) | Blue Dye | `#8EA6EA` |
| ![Brown](images/colours/brown.png) | Brown Dye | `#C9A07A` |
| ![Green](images/colours/green.png) | Green Dye | `#9ACB83` |
| ![Red](images/colours/red.png) | Red Dye | `#F2867D` |
| ![Black](images/colours/black.png) | Black Dye | `#4E4E52` |

**Mixing rules with a fixed result** (the order of the dyes never matters):

| Dye 1 | Dye 2 | Result |
|---|---|---|
| Red | Yellow | ![Orange](images/colours/orange.png) Orange |
| Blue | White | ![Light Blue](images/colours/light_blue.png) Light Blue |
| Red | White | ![Pink](images/colours/pink.png) Pink |
| Green | White | ![Lime](images/colours/lime.png) Lime |
| Blue | Red | ![Purple](images/colours/purple.png) Purple |
| Pink | Purple | ![Magenta](images/colours/magenta.png) Magenta |
| Black | White | ![Gray](images/colours/gray.png) Gray |
| Gray | White | ![Light Gray](images/colours/light_gray.png) Light Gray |
| Blue | Green | ![Cyan](images/colours/cyan.png) Cyan |
| Blue | Yellow | ![Green](images/colours/green.png) Green |
| Green | Red | ![Brown](images/colours/brown.png) Brown |
| Light Blue | Yellow | ![Lime](images/colours/lime.png) Lime |
| Magenta | White | ![Pink](images/colours/pink.png) Pink |
| Purple | White | ![Magenta](images/colours/magenta.png) Magenta |
<!-- colours:end -->

## How mixing works

Dyes behave like paint: they absorb light. Simply averaging two colours would turn yellow and blue into
grey. Sticky Notes therefore mixes in three steps:

1. **Known pairs** – the vanilla dye recipes and the classic paint pairs in the table above – give
   exactly the paper colour of the resulting dye.
2. **Any other pair** is mixed with a paint model (Kubelka–Munk): darker and with the hue you would
   expect from paint.
3. The mix is lightened to a **pastel paper** tone.

The same two dyes always give the same colour, in any order. The crafting preview shows the final colour
before you take the note out. Mixed notes show *"Colour: Mixed #RRGGBB"* in their tooltip.
