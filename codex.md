The **codex** is a collection of data libraries provided by the toolkit, consisting of the following:

# Components
## wards.codex.attributes
Contains `attributes`, a dictionary friendly nicknames for character cell attributes such as "bold", "underline", "dim", and "reverse".  _Note that different attributes behave differently in different environments and may not be available in a specific context.  This is a limitation of curses.  Additionally, "bold" and "dim" may perform erratically with colors beyond the seven standard curses colors (white, yellow, blue, red, green, cyan, magenta).  This is a limitation of curses, not the Wards toolkit._

## wards.codex.colors
Contains `hex_string`, a dictionary of 936 additional colors in hexadecimal format.  (Note that white, yellow, blue, red, green, cyan, and magenta have been commented out (and not included in the 936), because these are provided with curses.  Some environments render these colors erratically, so these can be commented out if needed, but be advised that they may develop erratic performance with certain character cell attributes.

## wards.codex.glyphs
Contains `glyphs`, a dictionary of friendly nicknames for [[glyphs]].

## ward.codex.keynames

Contains `KEYS`, a dictionary of non-character key ids and friendly names for them, and `PADTRANSLATION`, a dictionary of numeric keypad key ids and their non-keypad equivalents, for use in [[Keymaster]] functionality.



