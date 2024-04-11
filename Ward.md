# Description
The Ward class is the backbone class of the Wards toolkit.  It allows the user to designate a section of a [[Window]] or [[Screen]] and treat it as its own entity, with its own border, margins, [[styles]], and coordinates.

Wards exist within [[Containers]], which may be used to manage their size and position automatically.

# Location
_wards.core.ward_

# Methods

## Constructor
\_\_init\_\_(**self**, container, y_size, x_size, y_home=0, x_home=0, y_minimum=None, x_minimum=None, border=False, margin=0, span=1, style=None, borderstyle=None)

**container** _(required)_ - the [[Container]] object the ward exists within.  

**y_size, x_size** _(required)_ - the height and width of the area covered by the ward, measured in characters.  This can be specified as an integer, or if the Ward's size and position is managed by its Container, as MIN, MAX, or AUTO.

**y_home, x_home** _(optional, default 0,0)_ - the position within the Container where the upper left hand corner of the Ward is anchored.

**y_minimum, x_minimum** _(optional, defaults to None, None)_ - the minimum size (including borders and margins) that the Ward should be sized to.  

**border** _(optional, default False)_ - the border configuration.  If True, a simple one-line border will be drawn.  If a list or string, determines the characters (or [[glyphs]]) used to define the border, under the following criteria:
* single character or name of glyph - one character for all border positions
* three character list or string - first character defines the top and bottom, the second defines the sides, and the third defines the corner
* eight character list or string - left, right, top, bottom, top left, top right, bottom left, bottom right

**margin** _(optional, default 0)_ - the margin configuration.  If provided as a single integer, will define the margin for all four sides.  Can be configured with touples of integers or touples as follows:
* ( left_and_right, top_and_bottom )
* ( (left, right), (top, bottom) )
* ( (left, right), top_and_bottom )
* ( left_and_right, (top, bottom) )

**span** _(optional, default 1)_ - if this Ward's size an position are managed by the Container, and this value is higher than one, this Ward will be sized to fit the space that would otherwise be occupied by this number of Wards, including any spaces that would be between them.

**style** _(optional, default None)_ - The default [[style]] for this ward.  If this is not provided, will use the default style of the Container. (The ultimate default, if no styles are specified, is white text on a black background.)

**borderstyle** _(optional, default None)_ - the style used to draw the border.  If None, will use the default style of the Ward.

## .setup()
## .update()
## .nap()
## .refresh()
## .move_cursor()
## .get_attr()
## .find_style()
## .make_style()
## .name_style()
## .default_local_style()
## .style()
## .calculate_margins()
## .set_margins()
## .remove_offset()
## .container_coords()
## .window_coords()
## .point_in_bounds()
## .length_in_bounds()
## .glyph()
## .add_string()
## .insert_char()
## .hline()
## .vline()
## .rectangle()
## .draw_border()
## .wipe()
## .clear()
## .get_minimums()
## .is_visible()
## .show()
## .hide()