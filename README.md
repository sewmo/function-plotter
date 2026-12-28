# function-plotter

A minimal function plotter in about 500 lines of C, with SDL2 and TinyExpr.

**Created:** 15 February 2026 or earlier  
**Last changed:** 16 February 2026

![A function plotted in the window](preview.png)

This screenshot is from an early version, where the signs on the y axis were swapped. That has been fixed.

## About

Give it an expression, and it draws the graph. You can move around, zoom in and out, and hold the mouse button to read the value of f(x) at any point.

## Tools and libraries

- GCC
- [SDL2](https://www.libsdl.org) for the graphics
- SDL2_ttf for the text
- [TinyExpr](https://github.com/codeplea/tinyexpr) to read and calculate the expressions (included)

## Building

On Windows, you can download the repository as a ZIP file and extract it. It includes `plot.exe`.

On Linux, install SDL2 and SDL2_ttf and run:

```
gcc src/main.c src/tinyexpr.c -o plot -lSDL2 -lSDL2_ttf -lm
```

## Usage

Run it from the project folder, because it loads its font from `assets/`:

```
$ ./plot "sin(x) * 2" "RED"
```

The colour is optional. It can be `BLUE`, `RED`, `GREEN`, `BLACK` or `YELLOW`.

| Input | Action |
|---|---|
| W, A, S, D | Move |
| Scroll wheel | Zoom |
| Up, Down | Zoom in larger steps |
| Hold click | Show x and f(x) at the mouse |
| Q | Quit |

## Credits

TinyExpr is by Lewis Van Winkle, under the zlib license.

## License

MIT, see [LICENSE](LICENSE). This doesn't cover TinyExpr.
