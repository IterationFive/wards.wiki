The **Window** class encapsulates and manages a curses window. The functional difference between a Window and a Ward is that a window can be hidden and replaced without having to repopulate the area it occupies.  This can be used for a simple [[popup|popups]], a fullscreen [[menu|menus]], etc.

# Location

wards.core.window

# Methods

## Constructor

Arguments:

**screen** - A [[Screen]] object
        
**y_size, x_size** _(optional, default None)_ - int or None.  The dimensions of the Window.  If both are None, then the window will be size to fit the screen.
        
**y_home, x_home** _(optional, default 0) - int. The location the top left corner of the window occupies on the parent screen.  These coordinates
are NOT offset for borders and margins.  If you want to use coordinates that are offset, just feed them to screen.remove_offset().
            
**border** _(Optional, default False)_ - See [[Ward.\_\_init\_\_()|Ward#Constructor]]

**margin** _(optional, default 0)_ - See [[Ward.\_\_init\_\_()|Ward#Constructor]]

**keys** _(optional, default None)_ - for use with [[Keymaster]].  If None, will use the one from Screen.
**padtranslation** _(optional, default None)_ - for use with [[Keymaster]].  If None, will use the one from Screen.

## .show()

_Extends [[Ward.show()|Ward#show]]_

Brings the curses window to the front.

## .hide()

_Overrides [[Ward.hide()|Ward#hide]]_

Brings the parent screen (or supplied window) to the forefront.

Argument:

**replacement** _(optional, defaults to the screen)_ - The Window or Screen object to be brought to the forefront.  Note:  If the specified window does not fully occupy the space of this window, the uncovered space from this window will remain visible.

# Methods Inherited from Keymaster

[[Ward.configure_window|Ward#configure_window]]
[[Ward.reversed_keys|Ward#reversed_keys]]
[[Ward.adjust_key|Ward#adjust_key]]
[[Ward.get_key_by_ID|Ward#get_key_by_ID]]
[[Ward.get_key_by_name|Ward#get_key_by_name]]

# Methods Inherited from Container

[[.get_minimums()|Container#get_minimums]]
[[.adjust_contents()|Container#adjust_contents]]

(Note:  .get_minimums() is a vestigial function.  As a Window is not within a container, this function will not be called automatically, and there does not seem to be any reason to run it manually.)

# Methods Inherited From Ward
[[.setup()|Ward#setup]]
[[.update()|Ward#update]]
[[.adjust_contents()|Container#adjust_contents]]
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
[[.show()|Ward#show]]
[[.hide()|Ward#hide]]

