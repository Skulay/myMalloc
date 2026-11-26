*This project has been created as part of the 42 curriculum by alehamad.*

# ft_malloc

A dynamic memory allocator that replaces `malloc`, `free`, `realloc` and `calloc`, written from scratch in C on top of `mmap` and `munmap`.

![language](https://img.shields.io/badge/language-C-000000?style=flat-square)
![school](https://img.shields.io/badge/school-42-000000?style=flat-square)
![library](https://img.shields.io/badge/library-shared%20.so-000000?style=flat-square)

## Overview

**ft_malloc** is a shared library (`libft_malloc.so`) that provides its own `malloc`, `free`, `realloc` and `calloc`. Loaded with `LD_PRELOAD`, it replaces the libc allocator of any existing program, from `ls` to `bash`.

The goal of the project is to understand what happens behind a call to `malloc`:

- how memory is requested from the kernel with **`mmap`** and given back with **`munmap`**
- how big **zones** are cut into **blocks** to limit the number of system calls
- how a block header stores the information `free` needs, and why pointers must be **aligned**
- how freed blocks are **merged** to fight fragmentation
- how an allocator stays correct when several **threads** use it at once
- how a **shared library** can replace symbols of the libc

## Features

| Feature | Details |
|---|---|
| `malloc` | First fit in zones of the right type, the block is split if it is too big |
| `free` | Marks the block as free and merges it with its free neighbours; empty zones are given back to the system |
| `realloc` | Keeps the block in place when the new size still fits and stays the same type, otherwise allocates, copies and frees |
| `calloc` | `malloc` then fills with zeros, with an overflow check on `nmemb * size` |
| `show_alloc_mem` | Prints every zone and every used block, by increasing address |
| Alignment | Every returned pointer is aligned on 16 bytes |
| Thread safety | Every public function is protected by a global mutex |
| Robustness | Invalid pointers and double frees are ignored instead of crashing; `malloc(0)` returns a small valid block |
| System calls | Only `mmap`, `munmap`, `sysconf`, `write` and `pthread_mutex_*` are used |

### Zones

| Type | Block size | Zone size |
|---|---|---|
| TINY | 1 to 128 bytes | 4 pages (16 KiB), room for at least 100 blocks |
| SMALL | 129 to 1024 bytes | 26 pages (104 KiB), room for at least 100 blocks |
| LARGE | more than 1024 bytes | one `mmap` per allocation |

## Build

### Requirements

- Linux or macOS
- `cc` / `gcc` / `clang`
- `make`

### Compile

```bash
git clone <repository-url> ft_malloc
cd ft_malloc
make
```

This produces `libft_malloc_$HOSTTYPE.so` and a symbolic link `libft_malloc.so` pointing to it. When `HOSTTYPE` is empty, it is built from `uname -m` and `uname -s` (for example `libft_malloc_x86_64_Linux.so`). Some shells already define it, which gives names like `libft_malloc_x86_64.so`.

My [libft](https://github.com/Skulay/libft) is included in the `libft/` folder and built automatically.

### Make rules

| Rule | Action |
|---|---|
| `make` / `make all` | Build `libft.a`, the library and the `libft_malloc.so` link |
| `make clean` | Remove the `obj/` folder and libft objects |
| `make fclean` | Also remove the library, the link and `libft.a` |
| `make re` | `fclean` then `all` |

## Usage

Link a program with the library:

```bash
cc main.c -L. -lft_malloc -o prog
LD_LIBRARY_PATH=. ./prog
```

Replace the allocator of any existing program:

```bash
LD_PRELOAD=./libft_malloc.so ls -la
```

To print the state of the memory from a program, declare and call:

```c
void    show_alloc_mem(void);
```

## How it works

```
 malloc(size)
     │
     ▼
 get_type(size) ──► TINY / SMALL / LARGE
     │
     ▼
 find_free_block in the zones of that type (first fit)
     │
     ├── found ──► split_block if it is too big ──► return BLOCK_DATA(block)
     │
     └── none  ──► create_zone (mmap) ──► insert_zone (sorted by address) ──► split
```

### 1. Memory layout — `myMalloc.h`

Each zone starts with a `t_zone` header (32 bytes), followed by blocks placed one after the other. Each block starts with a `t_block` header (32 bytes), followed by the user's data:

```
[ t_zone | t_block | data | t_block | data | ... ]
```

```c
typedef struct s_block
{
    struct s_block  *prev;
    size_t          size;       // size of the data part
    size_t          user_size;  // size asked by the user, for show_alloc_mem
    int             is_free;
}   t_block;

typedef struct s_zone
{
    struct s_zone   *next;
    struct s_zone   *prev;
    size_t          size;       // multiple of the page size
    size_t          type;       // TINY, SMALL or LARGE
}   t_zone;
```

There is no `next` pointer in a block: the next block is found by jumping over the data, `NEXT_BLOCK(b) = BLOCK_DATA(b) + b->size`. Both headers are multiples of 16 bytes, checked at compile time with `_Static_assert`, so the data always stays aligned.

### 2. Zones — `zone.c`, `utils.c`

The size of a TINY or SMALL zone is computed so that it holds at least 100 blocks of the maximum size, then rounded up to the page size given by `sysconf`. Zones of the same type are kept in a doubly linked list sorted by address, inside one global `t_heap`.

### 3. Blocks — `block.c`

| Function | Role |
|---|---|
| `find_free_block` | First free block big enough, in every zone of the list |
| `split_block` | Cuts a block in two when the rest can hold at least a header and 16 bytes |
| `find_block` | Checks that a pointer really belongs to one of our blocks, used by `free` and `realloc` |
| `merge_with_next` | Joins two free neighbouring blocks |

### 4. free — `myFree.c`

The block is marked free and merged with its free neighbours. A LARGE zone is given back with `munmap` right away. An empty TINY or SMALL zone is given back too, unless it is the last one of its type, which is kept for the next allocations.

### 5. Threads — `global.c`

The public functions (`malloc`, `free`, …) only lock the global mutex and call an `_internal` version. The `_internal` functions never lock it, so `realloc` can call `malloc_internal` and `free_internal` without locking itself out.

## Project structure

```
.
├── myMalloc.h               # structures, macros, prototypes
├── global.c                 # global heap and mutex, public thread-safe wrappers
├── myMalloc.c               # malloc
├── myFree.c                 # free
├── myRealloc.c              # realloc
├── myCalloc.c               # calloc
├── myShowAlloc.c            # show_alloc_mem
├── zone.c                   # zone creation, insertion, removal
├── block.c                  # block search, split, merge
├── utils.c                  # page size, zone size, type of an allocation
├── libft/                   # my C library
└── Makefile
```

## Examples

```c
#include <stdlib.h>
#include <string.h>

void    show_alloc_mem(void);

int main(void)
{
    char    *a = malloc(42);
    char    *b = malloc(84);
    char    *c = malloc(3725);
    char    *d = malloc(48847);

    free(malloc(10));
    b = realloc(b, 100);
    show_alloc_mem();
    free(a);
    free(b);
    free(c);
    free(d);
    return (0);
}
```

```console
$ cc main.c -L. -lft_malloc -o prog && LD_LIBRARY_PATH=. ./prog
LARGE : 0x7074AF05A000
0x7074AF05A040 - 0x7074AF065F0F : 48847 bytes
LARGE : 0x7074AF06B000
0x7074AF06B040 - 0x7074AF06BECD : 3725 bytes
TINY : 0x7074AF06C000
0x7074AF06C040 - 0x7074AF06C06A : 42 bytes
0x7074AF06C110 - 0x7074AF06C174 : 100 bytes
Total : 52714 bytes
```

The data of the first block starts `0x40` bytes after the zone: 32 bytes of `t_zone`, then 32 bytes of `t_block`.

## Testing

- simple allocations, alignment, reuse after `free`, `realloc` growing and shrinking, `calloc`
- invalid pointers, double frees, huge sizes, `malloc(0)`
- stress tests with many allocations, and several threads at once
- real programs with `LD_PRELOAD`: `ls -laR /usr/include`, `bash`

Valgrind and AddressSanitizer cannot be used: they replace `malloc` themselves when the program starts, so their allocator runs instead of this one.

### Evaluation commands

```bash
# library name and link, no relink on a second make
make && ls -l libft_malloc* && make

# name follows HOSTTYPE
export HOSTTYPE=Testing && make re && ls -l libft_malloc*
unset HOSTTYPE && make re

# exported functions (malloc, free, realloc, calloc, show_alloc_mem)
nm -D libft_malloc.so | grep " T "

# external functions used (mmap, munmap, sysconf, write, pthread_mutex_*)
nm -u libft_malloc.so

# global variables (heap and mutex)
nm libft_malloc.so | grep -i " [bd] "

# replace the allocator of real programs
LD_LIBRARY_PATH=. LD_PRELOAD=./libft_malloc.so ls -la
LD_LIBRARY_PATH=. LD_PRELOAD=./libft_malloc.so bash -c 'echo hello'

# memory pages used ("Minor (reclaiming a frame) page faults")
LD_LIBRARY_PATH=. LD_PRELOAD=./libft_malloc.so /usr/bin/time -v ./prog

# system calls made by the allocator
LD_LIBRARY_PATH=. strace -c -e trace=mmap,munmap ./prog
```

## Resources

- `man 2 mmap`, `man 2 munmap`, `man 3 sysconf`, `man 3 pthread_mutex_lock`
- [glibc malloc internals](https://sourceware.org/glibc/wiki/MallocInternals)

## Author

| Login | Work |
|---|---|
| **alehamad** | Everything |
