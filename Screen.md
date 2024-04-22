The **Screen** class encapsulates and manages the curses screen object, acts as a top-level library for [[glyphs]], [[attributes]], and [[colors]], as well as providing automatic color management and keyboard interface tools.  Where the [[Ward]] class is the backbone of the code, the Screen object is the backbone of the environment; it is possible to build an entire application with nothing but a Screen object.  

# Location

_wards.core.screen_

# Local Methods 

## Constructor 

Arguments:
**y_size, x_size** _(optional, default None)_ - int or None.  The dimensions of the screen, in characters.  If None, the currents size of the terminal or shell window will be maintained, otherwise the screen will be resized (if possible).
 
**x_align**  _(optional, default CENTER)_ - CENTER, LEFT, or RIGHT.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**y_align**  _(optional, default TOP)_ - TOP, MIDDLE, or BOTTOM.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**orientation**  _(optional, default VERTICAL)_ - VERTICAL or HORIZONTAL.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**spacing**  _(optional, default 0)_ - int.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**border**  _(optional, default False)_ - True, False, or border configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]

**margin**  _(optional, default False)_ - True, False, or border configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]  

**codex** _(optional, defaults to provided [[codex]])_ - A module containing configuration for keys, colors, glyphs, and attributes.

## .cursor_on()

Makes the cursor visible as the standard blinking _

## .cursor_off()

Makes the cursor invisible.

## .cursor_block()

Makes the cursor visible as a block.  

## .cursor_set()

Argument:

*state* - 0, 1, or 2 - 
* 0 - Off
* 1 - blinking _
* 2 - block

## .echo()

Turns keyboard echo to the screen on or off.  (Keyboard echo is disabled by default.)

Argument:

**state** __(optional, default True)_ - Whether echo should be enabled (True) or disabled (False)

## .noecho()

Disables keyboard echo.

## .hide()

_overrides [[Ward.hide()|Ward#hide]]_

Deactivates the curses screen, returning to the shell/console environment.  (Note that this does not automatically exit the script.)

## .rgb256_to_1k()

Converts the standard 8-bit (0-255) RGB color values to the 0-1000 format used by curses.  Returns r,g,b

Arguments:

**r,g,b** - The RGB256 color values

## .hex_to_rgb1k()

Converts a hexadecimal color string to the 0-1000 RGB format used by curses. Returns r,g,b

Argument:

**hex_string** - The hexadecimal color, as a string, with or without the leading #

## .set_rgb1k_color()

Loads a color into the curses color configuration for use.  For internal use; the recommended way to add a new color is to define it.

Arguments:

**name** - the name the color will be called by
**r,g,b** the RGB1000 color value

## .define_rgb1k_color()

Loads an RGB1000 color into the color dictionary, but does not load it into curses.  

Arguments:

**name** - the name the color will be called by
**r,g,b** - RGB1000 color values



## .define_rgb256_color()

Loads an 8-bit RGB color into the color dictionary, but does not load it into curses.  

Arguments:

**name** - the name the color will be called by
**r,g,b** - RGB256 color values



## .define_rgb1k_color()

Loads a hexadecimal color into the color dictionary, but does not load it into curses.  

Arguments:

**name** - the name the color will be called by
**hex_string** - The hexadecimal color, as a string, with or without the leading #

## .import_rgb1k_colors()

Loads a set of RGB1000 colors into the dictionary of available colors.

Attribute:

**color_dict** - a dictionary with the color names as keys, and each RGB1000 color as a dictionary with keys 'r','g', and 'b'


## .import_rgb256_colors()

Loads a set of 8-bit RGB colors into the dictionary of available colors.

Attribute:

**color_dict** - a dictionary with the color names as keys, and each 8-bit RGB color as a dictionary with keys 'r','g', and 'b'


## .import_hex_colors()


Loads a set of hex colors into the dictionary of available colors.

Attribute:

**color_dict** - a dictionary with the color names as keys, and a hex string as the value.


## .import_color_codex()

Checks the supplied codex for dictionaries of colors, and if present, loads them into the library of available colors..  This is primarily for use in the constructor, and uses the codex supplied as a constructor argument (or the default codex), but can be run individually to import additional colors.  Note that any colors imported will override existing colors with the same name, and, additionally, attempting to redefine black, red, green, yellow, blue, magenta, cyan, or white can have unpredictable consequences when dealing with character cell attributes.

Argument:  

**codex** - see [[codex]].

## .import_attr_codex()

Checks the supplied codex for a dictionary of friendly names for character cell attributes, and if present, loads them into the library of nicknames.  This is primarily for use in the constructor, and uses the codex supplied as a constructor argument (or the default codex), but can be run individually to import additional attributes.  Note that any nicknames imported will override any nicknames already in the library.

Argument:  

**codex** - see [[codex]].

## .import_glyph_codex()

Checks the supplied codex for a dictionary of friendly names for special characters, and if present, loads them into the library of nicknames.  This is primarily for use in the constructor, and uses the codex supplied as a constructor argument (or the default codex), but can be run individually to import additional characters.  Note that any nicknames imported will override any nicknames already in the library.

Argument:  

**codex** - see [[codex]].

## .load_defined_color()

Takes a color from the color library and loads it into the curses configuration.

Argument:

**name** - string, the name of the color

## .color_pair()

Returns the curses ID of a color pair.  If a color pair has not be defined, it will define it.  If a color named has not been loaded, it will be loaded.  

Arguments:

**fg** - string; foreground (text) color

**bg** _(optional, default None (black))_ - background color

# Methods Inherited from Keymaster

[[Ward.configure_window|Ward#configure_window]]
[[Ward.reversed_keys|Ward#reversed_keys]]
[[Ward.adjust_key|Ward#adjust_key]]
[[Ward.get_key_by_ID|Ward#get_key_by_ID]]
[[Ward.get_key_by_name|Ward#get_key_by_name]]

# Methods Inherited from Container

[[.get_minimums()|Container#get_minimums]]
[[.adjust_contents()|Container#adjust_contents]]


(Note:  .get_minimums() is a vestigial function.  As a Screen is not within a container, this function will not be called automatically, and there does not seem to be any reason to run it manually.)

# Methods Inherited From Ward
[[.setup()|Ward#setup]]
[[.update()|Ward#update]]
[[.nap()|Ward#nap]]
[[.refresh()|Ward#refresh]]
[[.move_cursor()|Ward#move_cursor]]
[[.get_attr()|Ward#get_attr]]
[[.find_style()|Ward#find_style]]
[[.make_style()|Ward#make_style]]
[[.name_style()|Ward#name_style]]
[[.default_local_style()|Ward#default_local_style]]
[[.style()|Ward#style]]
[[.calculate_margins()|Ward#calculate_margins]]
[[.set_margins()|Ward#set_margins]]
[[.remove_offset()|Ward#remove_offset]]
[[.container_coords()|Ward#container_coords]]
[[.window_coords()|Ward#window_coords]]
[[.length_in_bounds()|Ward#length_in_bounds]]
[[.glyph()|Ward#glyph]]
[[.add_string()|Ward#add_string]]
[[.add_char()|Ward#add_char]]
[[.insert_char()|Ward#insert_char]]
[[.hline()|Ward#hline]]
[[.vline()|Ward#vline]]
[[.rectangle()|Ward#rectangle]]
[[.draw_border()|Ward#draw_border]]
[[.wipe()|Ward#wipe]]
[[.clear()|Ward#clear]]
[[.is_visible()|Ward#is_visible]]






