*For reasons unrelated to the code itself, this class is probably going to be removed, or at the very least completely rewritten, in favor of a single, universal keymonitor that runs at all times.*

The *Keymaster* class is used to process keyboard input.  It is used as a secondary parent for the [[Window]] and [[Screen]] classes, although it is capable of standing by itself without any of the code in the rest of the toolkit, barring the [[codex]] which provides friendly names for non-character keys and a dictionary to translate keys from the numeric keypad to their non-keypad equivalents.

_Important:  This class interacts directly with the curses window or screen object, and not the `Window` and `Screen` objects that are part of this toolkit.  Both `Window` and `Screen` hold the curses object as the `cursewin` property._

# Location
wards.core.keymaster

# Methods

## Constructor

_Note: The constructors for `Screen` and `Window` both call the constructor for this object, and both omit the timeout and activatekeypad arguments, forcing the defaults._

Arguments:

**window** - The curses window or screen object.  

**keys** _(optional, default is from the codex)_ - a dictionary of key ids for non-character keys and the friendly names for them.

**padtranslation** _(optional, default is from the codex)_ - a dictionary of key ids for the numeric keypad and their non-keypad counterparts.

**timeout** _(optional, default -1)_ - int.  The amount of time (in milliseconds) that requests for input should wait before timing out.  If -1, the function will wait until a key is pressed.

**activatekeypad** _(optional, default True)_ - boolean.  If True, the numeric keypad will be available for input.

## .configure_window()

Used to modify the timeout and keypad settings after construction.

Arguments:

**timeout** _(optional, default -1)_ - int.  The amount of time (in milliseconds) that requests for input should wait before timing out.  If -1, the function will wait until a key is pressed.

**activatekeypad** _(optional, default True)_ - boolean.  If True, the numeric keypad will be available for input.

## .reversed_keys()

Creates and returns a key dictionary with the values and names reversed.

## .adjust_key()

Used to adjust the value of a key as requested.  If the key does not require adjustment, will return the key value unchanged.

Arguments:

**key** - the curses key value to be checked

**translateKeypad** _(optional, default True)_ If True, and the key is from the numeric keypad, will return the value of the non-keypad equivalent.

**forceLowecase** _(optional, default False)_ - If True, and the key is an uppercase letter, will return the value of the lowercase equivalent.

## .get_key_by_ID()

Requests keyboard input, and returns the key value or False if the request times out.

Arguments:

**translateKeypad** _(optional, default True)_ If True, and the key is from the numeric keypad, will return the value of the non-keypad equivalent.

**forceLowecase** _(optional, default False)_ - If True, and the key is an uppercase letter, will return the value of the lowercase equivalent.

## .get_key_by_name()

Requests keyboard input, and returns the character or friendly name of the key pressed, or False if the request times out.

ArgumentS:

**translateKeypad** _(optional, default True)_ If True, and the key is from the numeric keypad, will return the value of the non-keypad equivalent.

**forceLowecase** _(optional, default False)_ - If True, and the key is an uppercase letter, will return the value of the lowercase equivalent.

