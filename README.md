# No-Click Touchpad: Tap & Hold

Right-click and drag with taps and holds, for touchpads whose click no longer works.
It's also handy if you'd rather tap than press.

## Right-click
Tap the bottom right corner of the touchpad with one finger to right-click. You can
switch to the bottom left corner in the mod's settings. Without the mod, a tap in
that corner is a normal left click.

To avoid right-clicking by accident, set "Taps to right-click" to two. Then you tap
the corner twice, as fast as a double-click, and a single tap there does nothing.
How fast is set by Windows' double-click speed (Settings > Bluetooth & devices >
Mouse > Additional mouse settings).

If you'd rather keep a single corner tap as a left click, choose "Two taps, one tap
left-clicks". A single tap there then left-clicks once the double-click time has
passed, so it comes about half a second late.

## Drag
Rest two fingers on the touchpad and keep them still for a moment. A ring appears
around the pointer to show that a drag has started. Move your fingers to select text
or move a window, and lift them to let go. Two-finger scrolling is paused while a drag
is on, so the window under the pointer doesn't scroll, and comes back when it ends.

To scroll while dragging, hold the item still just inside the top or bottom edge of
the list or page. File Explorer and browsers then scroll on their own.

A drag that starts on text selects whole words, so a word is never cut in half.
The selection stays when you lift your fingers: hold two fingers on it again to
drag it somewhere.
Start on anything else (a file, a window, a picture) and it drags as usual.

The mod only knows about text it selected itself. A hold on text you selected
another way (keyboard, mouse, a double-tap) starts a new word selection instead of
picking it up. Turn off "Select whole words" if you'd rather drag those.

If you use Mouse Without Borders or a similar tool, turn on "Stay off the screen
edges", so a drag doesn't carry the pointer over to another PC. It's off by default
because it gets in the way of snapping windows to the screen edges and of an
auto-hidden taskbar. It doesn't cover the moment after you lift your fingers, when
one finger moves the pointer.

To copy instead of move, tap a third finger on the touchpad while dragging. The ring
turns orange, and dropping the item copies it, like holding Ctrl. Tap again to go
back to moving. If Windows' three-finger tap (Settings > Bluetooth & devices >
Touchpad > Three-finger gestures) is set to something, it may run as well, so set it
to "Nothing" to use this.

To scroll, move two fingers straight away instead of holding them still first.
Pinching or rotating two fingers won't start a drag.

On a small touchpad, a long drag can run out of room. Set "Time to reposition fingers"
in the mod's settings to keep the drag going for a moment after you lift your fingers,
so you can put them back down and carry on. During that moment, a one-finger tap ends
the drag right away.

![Selecting text with a two-finger drag, ring around the pointer](https://raw.githubusercontent.com/mario0318/windhawk-mods/readme-images/no-click-touchpad-tap-and-hold/drag-ring-select-1.png)

![The ring stays on the pointer until the fingers lift](https://raw.githubusercontent.com/mario0318/windhawk-mods/readme-images/no-click-touchpad-tap-and-hold/drag-ring-select-2.png)

## Requirements
The touchpad has to be a Precision Touchpad, which most laptops from the last several
years have. Some older touchpads aren't supported.

In Settings > Bluetooth & devices > Touchpad, keep "Tap with a single finger to
single-click" on, since the corner right-click needs it. Turning off "Tap twice and
drag" there is recommended, because with it on Windows waits a moment after every tap
to see whether a drag follows. With two taps to right-click, it has to be off, or the
two taps can come out as a left click. If letting go of a two-finger hold too early opens a
menu, turn off "Tap with two fingers to right-click" as well.

If you also use the Touchpad Relaxed Hand Tracking mod, turn off its two-finger option
so the two mods don't both react to the same gesture.

## Limitations
While you drag, a mouse wheel doesn't scroll. Before Windows 11 24H2, some apps may
still scroll a little while you drag.

On Windhawk 1.x, neither the right-click nor the drag works in apps running as
administrator. On a regular (not portable) install of Windhawk 2.0, both work there too.

## Issues
Bugs and feature requests go on the [issues
page](https://github.com/mario0318/no-click-touchpad-tap-and-hold/issues).

Install it from [Windhawk](https://windhawk.net/mods/no-click-touchpad-tap-and-hold). Report bugs in [Issues](https://github.com/mario0318/no-click-touchpad-tap-and-hold/issues).
