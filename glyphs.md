**Glyphs** are special characters that do not appear on a conventional US Keyboard, but nonetheless exist among the characters that curses can output to the screen.  Access to a variety of these characters is simplified via [[Ward.glyph()|Ward#glyph]], although the glyph library is actually loaded and accessed through the [[Screen]] object.

The glyphs library (ward.codex.glyphs) is just the definition of a single dictionary, with the key being the name of the glyph, and the value being either the value of a curses property (such as 'ACS_PI') or an integer corresponding to the curses character value.

For obvious reasons, actually putting the symbols into this document is impractical.

# Defined Glyphs

## Curses Definitions

The following items are named for their appearance in the curses documentation.
* bbss (ACS_BBSS)
* block (ACS_BLOCK)
* board (ACS_BOARD)
* bsbs (ACS_BSBS)
* bssb (ACS_BSSB)
* bsss (ACS_BSSS)
* btee (ACS_BTEE)
* bullet (ACS_BULLET)
* ckboard (ACS_CKBOARD)
* darrow (ACS_DARROW)
* degree (ACS_DEGREE)
* diamond (ACS_DIAMOND)
* gequal (ACS_GEQUAL)
* hline (ACS_HLINE)
* lantern (ACS_LANTERN)
* larrow (ACS_LARROW)
* lequal (ACS_LEQUAL)
* llcorner (ACS_LLCORNER)
* lrcorner (ACS_LRCORNER)
* ltee (ACS_LTEE)
* nequal (ACS_NEQUAL)
* pi (ACS_PI)
* plminus (ACS_PLMINUS)
* plus (ACS_PLUS)
* rarrow (ACS_RARROW)
* rtee (ACS_RTEE)
* s1 (ACS_S1)
* s3 (ACS_S3)
* s7 (ACS_S7)
* s9 (ACS_S9)
* sbbs (ACS_SBBS)
* sbsb (ACS_SBSB)
* sbss (ACS_SBSS)
* ssbb (ACS_SSBB)
* ssbs (ACS_SSBS)
* sssb (ACS_SSSB)
* ssss (ACS_SSSS)
* sterling (ACS_STERLING)
* ttee (ACS_TTEE)
* uarrow (ACS_UARROW)
* ulcorner (ACS_ULCORNER)
* urcorner (ACS_URCORNER)
* vline (ACS_VLINE)

# Additional definitions

The following entries have been added to the [[codex]].

* euro
* copyright
* squared
* cubed
* onequarter
* onehalf
* threequarters
* yen
* divisor
* <<
* \>\>
* up?
* cent
* paragraph
* section
