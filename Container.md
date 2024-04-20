The **Container** class is for [[Wards|Ward]] that manage the size and/or position of other Wards, including (but not limited to) other Containers objects.  By default, any child of Ward or Container except for [[Screen]] and [[Window]] objects can be managed by a container.

# Local Methods

## Constructor

Arguments:

**y_size, x_size** - int or None.  The dimensions of the Container, in characters.  

**y_home, x_home** _(optional, default 0,0)_ - the position within the Container where the upper left hand corner of the Ward is anchored.
 
**x_align**  _(optional, default CENTER)_ - CENTER, LEFT, or RIGHT. Sets how the contents of the Container are aligned horizontally.

**y_align**  _(optional, default TOP)_ - TOP, MIDDLE, or BOTTOM. Sets how the contents of the Container are aligned vertically.

**orientation**  _(optional, default VERTICAL)_ - VERTICAL or HORIZONTAL.  

Sets whether the contents are arranged as column (VERTICAL) or row (HORIZONTAL).

**spacing**  _(optional, default 0)_ - int, MAX, or AUTO.  The distance (in characters) between individual wards.  MAX will cause this to be set to the largest possible amount while still being kept to a uniform number.  AUTO does the same thing, except an additional space is placed at the beginning (top or left) and end (bottom or right).  

**border**  _(optional, default False)_ - True, False, or border configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]

**margin**  _(optional, default False)_ - 0 or margin configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]  

## .manage_contents()

Overrides [[Ward.manage_contents()|Ward#manage_contents]]

This method is called during show().  It checks each Ward it manages for its sizing configuration, then calculates the size and position of each Ward, updates the Ward's configuration, and calls show() on each Ward.  

## .get_minimums()

Overrides [[Ward.get_minimums()|Ward#get_minimums]]

Returns y,x for the minimum size for this Container, based on both its own configuration and the size and configuration of its contents.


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
[[.get_minimums()|Ward#get_minimums]]
[[.is_visible()|Ward#is_visible]]
[[.show()|Ward#show]]
[[.hide()|Ward#hide]]