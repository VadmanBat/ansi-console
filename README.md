[English](README.md) | [Русский](README.ru.md)

# ansi-console

A small static C++ library for color and cursor control in a console, plus clipboard helpers.

`ansi::print` writes a string and colors every `[...]` span with the next `ansi::Color` argument. Spans can nest. A literal bracket is written as `^[` / `^]`. Colors are the 16 Windows console colors (`Black`…`LightWhite`) in `ansi::Color`.

Other calls:

- cursor: `get_cursor_position`, `set_cursor_position`, `move_cursor_relative`
- color: `init_colors`, `fg`, `set_console_color`, `reset_console_color`
- clipboard: `get_clipboard_text`, `set_clipboard_text`
- `get_hidden_input`, `clear`
- on Windows, `print` can temporarily switch the output code page (`{...}`, for example 1251)

A short style note for this repository is in [code-style.md](code-style.md).

## Build

CMake 3.31+. The library target is `ansi::ansi`. A top-level build also compiles `examples/main.cpp` into `ansi-example`.

```bash
cmake -S . -B cmake-build-release -DCMAKE_BUILD_TYPE=Release
cmake --build cmake-build-release
```

```cmake
add_subdirectory(path/to/ansi-console)
target_link_libraries(my_app PRIVATE ansi::ansi)
```

```cpp
#include "ansi/ansi.h"

ansi::print("Text [in red] and [in green] back to normal\n",
            ansi::Color::LightRed,
            ansi::Color::LightGreen);
```

In CLion, a Release profile with this source directory is enough. On Windows with MSYS2, an UCRT64 kit works as with the other C++ projects here.
