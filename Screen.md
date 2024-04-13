The **Screen** class encapsulates and manages the curses screen object, acts as a top-level library for [[glyphs]], [[attributes]], and [[colors]], as well as providing automatic color management and keyboard interface tools.  Where the [[Ward]] class is the backbone of the code, the Screen object is the backbone of the environment; it is possible to build an entire application with nothing but a Screen object.  

# Location

_wards.core.screen_

# Methods 

## Constructor 

Arguments:
**y_size, x_size** _(optional, default None)_ - int or None.  The dimensions of the screen, in characters.  If None, the currents size of the terminal or shell window will be maintained, otherwise the screen will be resized (if possible).
 
**x_align**  _(optional, default CENTER) - CENTER, LEFT, or RIGHT.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**y_align**  _(optional, default TOP) - TOP, MIDDLE, or BOTTOM.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**orientation**  _(optional, default VERTICAL) - VERTICAL or HORIZONTAL.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**spacing**  _(optional, default 0) - int.  See [[Container:\_\_init\_\_()|Container#Constructor]]

**border**  _(optional, default False) - True, False, or border configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]

**margin**  _(optional, default False) - True, False, or border configuration. See [[Ward:\_\_init\_\_()|Ward#Constructor]]  

**codex** _(optional, defaults to provided [[codex]])_ - A module containing configuration for keys, colors, glyphs, and attributes.
