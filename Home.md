This is a python clone of the old xsnow package. It works by producing a transparent 'always on top' window that passes all its events through to whatever is behind it, so it doesn't need to draw on the root window. None of the code is taken from the original, though the images were very much derived from those supplied with xsnow.

Known limitations:
* not many options (yet!).
* Systems like the raspberry pi that don't support transparency run this on top on a black background.

