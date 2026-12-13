# ft_printf

A re-implementation of the core of C's `printf`, built as a static library on top of `write`.

`42 Lausanne · C · Linux`

## Overview

The task is to recode `printf` for a subset of conversions, without using the real `printf` family. Output goes to stdout through `write`, arguments are read with `<stdarg.h>`, and the function returns the number of characters printed, like the original. The result is packaged as `libftprintf.a`.

## Features

| Conversion | Output |
|---|---|
| `%c` | single character |
| `%s` | string (`(null)` for a NULL pointer) |
| `%d` / `%i` | signed decimal |
| `%u` | unsigned decimal |
| `%x` / `%X` | hexadecimal, lower / upper case |
| `%p` | pointer address with `0x` prefix |
| `%%` | literal `%` |

Field width, precision and flags (`-`, `0`, `#`, `+`, space) are not handled.

## How it works

- `ft_printf` walks the format string once. Plain characters are written directly. On `%`, it passes the next character and the `va_list` to `convert`, which picks the right helper and returns how many bytes it wrote.
- Each conversion has its own small function: `ft_putnbr`, `ft_putunbr`, `ft_putnbrbasehex`, `ft_putptr`, `ft_putstr`, `ft_putchar`. They all return a byte count, which `ft_printf` sums for its return value.
- Numbers are printed recursively: divide by the base until a single digit is left, then print on the way back up. `ft_putnbr` special-cases `INT_MIN`, because `-n` would overflow.
- `ft_putptr` casts the pointer to `unsigned long long` so the full 64-bit address is printed in base 16.

## Build & run

```sh
make        # builds libft (in ./libft) and libftprintf.a
make clean
make fclean
make re
```

```c
#include "ft_printf.h"

int main(void)
{
    int n = ft_printf("Hex: %x, ptr: %p, str: %s\n", 255, (void *)0, (char *)0);
    ft_printf("%d\n", n);
    return (0);
}
```

```sh
cc -Wall -Wextra -Werror main.c -L. -lftprintf -o demo
./demo
Hex: ff, ptr: 0x0, str: (null)
31
```

## Project structure

```
ft_printf/
├── Makefile
├── ft_printf.h
├── ft_printf.c          format parsing and dispatch
├── ft_put*.c            one helper per conversion
└── libft/               my Libft, built first by the Makefile
```

## What I learned

- How variadic functions work in C (`va_start`, `va_arg`, `va_end`) and why `char` arguments are read back as `int`.
- Counting output bytes through every helper so the return value matches `printf`.
- Handling edge cases like `INT_MIN`, NULL strings and NULL pointers.
