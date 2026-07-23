Adding UTF-8 support to text boxes enabled the users to type any characters. Rendering them, however, is other of the open questions of this project.

## Font requirements
- 8x8 pixel cap size to emulate NES sprite size. Monospace isn't necessary since SMA4.
- Vertical strokes 2 pixels thick show as 1 pixel thick on CRT TVs. Again, that was solved by the Game Boy screens

## Official fonts
Super Mario Bros 3 for the NES has sprites for the full English alphabet.

![All the glyphs](https://github.com/BrownieO/mari0-2/blob/master/other/mario%20credits%20font.png)

Super Mario Advance 4 for the GBA supports 4 more European languages and thus has 2 fonts:
- A completely new font with all of the necessary European diacritics
- The old font in the form of hardcoded sprites of text blocks with small differences, thicker outlines, variable width, ascenders and descenders.
- Both fonts also have new lowercase glyphs.

![All the glyphs of the old updated font](https://github.com/BrownieO/mari0-2/blob/master/other/mario%20advance%20font%202.png)
![All the glyphs of the new font](https://github.com/BrownieO/mari0-2/blob/master/other/mario%20advance%20font.png?)

#### Common
| Glyph | Feature |
| --- | --- |
| C | Asymmetric outline |

#### NES vs GBA
| Glyph | NES | GBA |
| --- | --- | --- |
| C | Asymmetric outline | Symmetric outline |
| J | Thick terminal | Thin terminal |
| N | Uppercase | Big lowercase |
| S | Thick base | Thick center |
| W | Thick right | Thick left
| Y | Straight arms | Diagonal arms |

#### GBA old vs new
| Glyph | Old | New |
| --- | --- | --- |
| A | Symmetric | Left slant |
| B | Equal bowls | Wide lower bowl |
| M | Uppercase | Big lowercase
| Q | Met bowl | Bisecting bowl |
| X | Right stroke in front | Both strokes cross |
| a | Straight with tail | Diagonal without tail |
| b | Straight center | Curved center |
| h | Straight center | Curved center |
| n | Straight shoulder | Curved shoulder |
| q | Straight center. Narrow bowl | Curver shoulder. Wide bowl |
| w | Straight arms. Thick left | Diagonal arms. Equal thickness |


## Decision
The three fonts were combined into one for this project in this priority:
1. Old GBA font
2. NES font
3. New GBA font

And I made the following decisions:
- Uppercase N and M
- b, d, p and q width and x-height match the other glyphs

TODO: un-squish the glyphs with diacritics once the hardcoded height is fixed

## Problems
### With sprite fonts
- Outlines are included on the sprites. That leads to...
- Worse variabe width
- No kerning
- No ligatures (no Arabic)
- Good for the HUD

### With vector fonts
- Need outline shader
- Worse performance
- Good for everything that isn't the HUD

### Other
- TODO: Fix the hardcoded font height
- TODO: Commission Japanese font. There are too little glyphs on the Japanese SMA4 title screen, I don't know Japanese and I have found no similar font.