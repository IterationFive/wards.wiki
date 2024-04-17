The **Ward** class is the backbone class of the Wards toolkit.  It allows the user to designate a section of a [[Window]] or [[Screen]] and treat it as its own entity, with its own border, margins, [[styles]], and coordinates.

Wards exist within [[Containers]], which may be used to manage their size and position automatically.

# Location
_wards.core.ward_

# Methods

## Constructor
Arguments:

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

This method is blank; it is run at the end of the constructor and exists to allow custom wards to setup the environment.

## .update()

This method is blank; it is run as part of .show() and exists to allow child classes to populate themselves with the 
information they are supposed to contain.

## .adjust_contents()

This method is blank; it exists for the purpose of holding the place for the same function [[Container]].

## .nap()

A wrapper for curses.napms().  Pauses processing for the specified number of milliseconds.

Arguments:

**ms** - the number of milliseconds to wait.

## .refresh()

a wrapper for curses window refresh; causes all changes made since the last refresh to be written to the screen.


## .move_cursor()

Moves the curses cursor to the specified place within the Ward.

Arguments:

**y,x** - the coordinates in question.

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins. 

## .get_attr()

Returns the curses numerical value of of a curses character cell attribute.  Note that this is primarily for internal use, 
as styles exist to simplify attribution.

Argument:

**name** - a string identifying the character cell attribute.  

## .find_style()

Checks to see if a given style definition is available.  If the style does not exist in the local style dictionary, the same function will be run on the Container-- a process that will repeat until a definition is found or the screen object returns False.  Returns a style dictionary or False.

Argument:

**name** - The name of the style definition.

## .make_style()

Converts style options into a style dictionary.  

Argument:

**options** - can be a string or a list of strings.  If a string, will be converted into a list, split by comma.  

The first item in the list can be an existing style definition, in which case all additional items will be treated 
as character cell attributes.

If the first item in the list is a color, it will be the foreground color.  In this case, if the second option 
is a color, it will be the background color.  Any additional options will be treated as character cell attributes.

Any colors specified will be loaded into the curses color configuration automatically, if they have not already been
loaded.

## .name_style()

Provides a local name for a style definition.  Defining a name locally will prevent the definition from being loaded from
a Container, but if this ward is a container, it will provide the definition to any wards it contains that do not have the
definition defined themselves.  

The style named default will be used when no style is specified or when a style is called for but not defined.

Arguments:

**name** - string - the name of the style.

**options** -- the style definition.  See .make_style()

## .default_local_style()

Defines a style unless it has already been defined locally.  Primarily for defining styles in constructors.

Arguments:

**name** - string - the name of the style.

**options** -- the style definition.  See .make_style()

## .style()

Transforms a style definition into the curses numerical code.  

Argument:

**options** -- the style definition.

## .calculate_margins()

Returns top, bottom, left, right indicating the size of each margin based on the provided configuration.

Arguments:

**border** - boolean, indicates the existence of a border

**margin** - the margin configuration, as integer or touples.  

## .set_margins()

Establishes the internal dimensions of the ward based on its configuration.

## .remove_offset()

By default, coordinates are given referring to the area inside the margins.  This method adds
the value of the top and left margins, respectively, and returns their absolute position within
the ward.

Arguments:

**y,x** - The offset coordinates.

## .container_coords()

Returns y and x coordinates for the container that correspond to the given internal coordinates.

Arguments - 

**y,x** - The internal coordinates

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.

## .window_coords()

Returns y and x coordinates for the window or screen that correspond to the given internal coordinates.

Arguments - 

**y,x** - The internal coordinates

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.

## .point_in_bounds()

Returns boolean indicating whether the given coordinates fall within the boundaries of the ward.  

Arguments - 

**y,x** - The internal coordinates

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, will determine if the given coordinates fall within the absolute boundaries, rather than the area within the border and margins.

## .length_in_bounds()

Returns booleans or an integer for left, right indicating whether a string of a given length at a given position will fall within the allowable bounds of the ward,as follows:
* True - the position and length are clear on this side
* False - the position and length fall completely out of bounds
* int - Part of the length will fit, but this many characters need to be removed from this side.

Arguments - 

**y,x** - The internal coordinates of the starting position

**length** - The length of the string

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, will determine if the given length falls within the absolute boundaries, rather than the area within the border and margins.

## .glyph()

Returns the curses numerical indicator of a special character that has been defined as a [[glyph]].

Argument:

**glyph** - a string identifying a defined glyph

## .add_string()

The primary method used for displaying text within a Ward.  Will not display text outside the bounds of the Ward. 


Arguments - 

**y,x** - The internal coordinates of the starting position

**string** - The length of the string

**style** - _(optional, default None)_ a named style or style definition to apply to this text

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored.  

## .add_char()

Arguments - 

**y,x** - The internal coordinates of the starting position

**char** - a single character or glyph name.

**style** - _(optional, default None)_ a named style or style definition to apply to this character

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored.  


## .insert_char()

Inserts a single character at the given coordinates, and offsets all text from that point one character to the right.

**WARNING:  THIS IS A PASSTHROUGH DIRECTLY TO curses.  "All text" EXPLICITLY INCLUDES BORDERS AND ANYTHING TO THE RIGHT OF THE WARD.  This is primarily for internal use, and now that I'm typing the documentation I'm not entirely sure I'm going to leave it in.**

Arguments - 

**y,x** - The internal coordinates of the starting position

**char** - a single character or glyph name.

**style** - _(optional, default None)_ a named style or style definition to apply to this character

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored. 


## .hline()

Draws a horizontal line of the given length at the given coordinates.  Will not extend outside the bounds of the Ward.

Arguments - 

**y,x** - The internal coordinates of the starting position

**length** - The length (in characters) of the line.

**char** - _(optional, default None)_ a single character or glyph name to be used to draw the line.  If None, the default character of a horizontal line will be used.  

**style** - _(optional, default None)_ a named style or style definition to apply to the line

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored. 

## .vline()

Draws a vertical line of the given length at the given coordinates.  Will not extend outside the bounds of the Ward.

Arguments - 

**y,x** - The internal coordinates of the starting position

**length** - The length (in characters) of the line.

**char** - _(optional, default None)_ a single character or glyph name to be used to draw the line.  If None, the default character of a horizontal line will be used.  

**style** - _(optional, default None)_ a named style or style definition to apply to the line

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored. 

## .rectangle()

Draws a rectangle. Will not draw any part of the rectangle that is outside the bounds of the Ward.

Arguments - 

**y,x** - The internal coordinates of the starting position

**height** - The height (in characters) of the rectangle

**width** - The width (in characters) of the rectangle

**char** - a single character or glyph name.

**style** - _(optional, default None)_ a named style or style definition to apply to this character

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored. 

## .draw_border()

Draws the border as defined by existing configuration.   

## .wipe()

Replaces all content in a given rectangle with a single character (defaults to a blank space).

Arguments - 

**y,x** - The internal coordinates of the starting position

**height** - The height (in characters) of the rectangle

**width** - The width (in characters) of the rectangle

**char** - _(optional, defaults to a blank space)_ - a single character or glyph name.

**style** - _(optional, default None)_ a named style or style definition to apply to this character.  If None, the default style for the ward will be used.

**offset** _(optional, default True)_ - specifies whether the coordinates have been offset to account for borders and margins.  If False, 
border and margin limitations will be ignored. 

## .clear()

Replaces the entire area of the ward with a blank space in the default style, then executes .draw_border().  

## .get_minimums()

Returns y,x with the defined minimums.  This is a function that children will want to override with their own system of determining these values.

## .is_visible()

Returns boolean indicating whether a Ward is both set to visible and contained within a visible Container.  

## .show()

Sets the Ward to visible, then (unless the Ward is inside a Container that is not visible) runs .clear(), .adjust_contents(), and .update().  **This function must be run before any of the output functions will work.**

Argument:

**enable** _(optional, default False)_ - If set to False, this function will not run if the Ward is disabled.  If True, the Ward will be re-enabled.

## .hide()

Sets the ward to invisible and erases the area it occupies, calling refresh when complete.

Argument:

**disable** _(optional, default=False)_ - If true, will disable the ward completely.