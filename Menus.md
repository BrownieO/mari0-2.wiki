The Menus state is a stripped down version of the Editor state. Plus, it can load different GUI objects instead of a single hardcoded one.

To use it, first require all your GUI classes in the Menus.windowClasses array.
Then, run Menus:newWindow(windowClass) and Menus:changeWindow(oldWindow, windowClass).