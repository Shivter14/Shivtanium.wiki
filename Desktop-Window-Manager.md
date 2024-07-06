The Shivtanium DWM uses `set /p` for input. By default, it's started with an open file for input; Along with the Shivtanium Kernel being able to launch applications with set-up pipes, Anything printed to `stdout` in Shivtanium apps is redirected to DWM.

# Syntax
> Note that the spaces between arguments are `<tab>`. In this way, you can input spaces into (for example) the Window Title.
### Creating windows:
```¤CW	<ID>	<x>	<y>	<width>	<height>	<title>	[<theme>]```
- `ID` - The window ID.
- `x`, `y` - The window position on the console. Can be changed later.
- `width`, `height` - The window size. Minimum size: `12`, `3`
- `title` - The window title. (Note: Escape sequences in the title are not supported.)
- `theme` - The window theme. Themes are pre-loaded on DWM load from the resource pack's `themes` folder.
### Modifying windows:
```¤MW	<ID>	<attribute>=<value>	<another attribute>=<value>	...```
- `attribute` - A window attribute. Windows have a wide selection of attributes; Some examples might help:

  - `x`, `y` - The window position on the console.
  - `l<n>` - Text on line `<n>`.
  - `o<n>` - Overlay on line `<n>`. Can be used for buttons & text inputs.

Example: `¤MW	<ID>	l2=  Hello, world.` - Displays `  Hello, world.` on line 2. (The 2 spaces are for padding)