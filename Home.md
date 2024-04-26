The Wards toolkit is designed to be a more intuitive interface to [[curses|https://docs.python.org/3/howto/curses.html]].  

Its primary purposes are:

* eliminate curses' tendency to throw errors at every little thing, up to and including writing a string that reaches the lower right hand corner of the screen
* provide tools for organizing content
* provide an automated structure for dealing when the user resizes the terminal (functionality pending)
* simplify usage of colors, color pairs, and character cell attributes
* simplify interface with the keyboard
* provide templates for common types of interface elements, such as popups and different types of menus

The following functionality is still mid-implementation

* provide an automated structure for dealing when the user resizes the terminal. _The basic structure is in place, but it turns out the method originally planned for use is not platform-independent.  This is going to require a rewrite of the keyboard interface, but this may result in improved functionality; the rewrite was already on the "We'll get to it" list._

The following functionality is planned:

* implement a scripting language for multi-colored, multi-formatted text.
* implement an extension to that language for basic animation.
