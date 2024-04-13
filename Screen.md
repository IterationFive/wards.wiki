The **Screen** class encapsulates and manages the curses screen object, acts as a top-level library for [[glyphs]], [[attributes]], and [[colors]], as well as providing automatic color management and keyboard interface tools.  Where the [[Ward]] class is the backbone of the code, the Screen object is the backbone of the environment; it is possible to build an entire application with nothing but a Screen object.  

# Location

_wards.core.screen_

# Methods 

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

Deactivates the curses screen.







