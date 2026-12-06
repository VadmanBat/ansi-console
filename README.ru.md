[English](README.md) | [Русский](README.ru.md)

# ansi-console

Небольшая статическая библиотека на C++ для цвета и курсора в консоли, а также для работы с буфером обмена.

`ansi::print` печатает строку и раскрашивает каждый фрагмент `[...]` следующим аргументом `ansi::Color`. Фрагменты можно вкладывать друг в друга. Литеральную скобку пишут как `^[` / `^]`. Цвета — 16 цветов консоли Windows (`Black`…`LightWhite`) в перечислении `ansi::Color`.

Другие вызовы:

- курсор: `get_cursor_position`, `set_cursor_position`, `move_cursor_relative`
- цвет: `init_colors`, `fg`, `set_console_color`, `reset_console_color`
- буфер обмена: `get_clipboard_text`, `set_clipboard_text`
- `get_hidden_input`, `clear`
- в Windows `print` может временно сменить кодовую страницу вывода (`{...}`, например 1251)

Краткая заметка о стиле этого репозитория — в [code-style.md](code-style.md).

## Сборка

CMake 3.31+. Цель библиотеки — `ansi::ansi`. При сборке как корневого проекта также компилируется `examples/main.cpp` в `ansi-example`.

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

ansi::print("Текст [красным] и [зелёным] снова обычный\n",
            ansi::Color::LightRed,
            ansi::Color::LightGreen);
```

В CLion достаточно профиля Release с этим каталогом исходников. В Windows в MSYS2 подойдёт набор UCRT64, как и для остальных здешних проектов на C++.
