The **Window** class encapsulates and manages a curses window.

# Location

wards.core.window

# Methods

## Constructor

Arguments:

**screen** - A [[Screen]] objecty_size: int or None
        
**y_size, x_size** _(optional, default None)_ - int or None.  The dimensions of the Window.  If both are None, then the window will be size to fit the screen.
        
**y_home, x_home** _(optional, default 0) - int. The location the top left corner of the window occupies on the parent screen.  These coordinates
are NOT offset for borders and margins.  If you want to use coordinates that are offset, just feed them to screen.remove_offset().
            
**border** _(Optional, default False)_ - See [[Ward.__init__()|Ward#constructor]]

**margin** _(optional, default 0)_ - See [[Ward.__init__()|Ward#constructor]]

**keys** _(optional, default None)_ - for use with [[Keymaster]].  If None, will use the one from Screen.
**padtranslation** _(optional, default None)_ - for use with [[Keymaster]].  If None, will use the one from Screen.
