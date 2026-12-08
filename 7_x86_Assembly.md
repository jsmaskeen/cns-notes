\clearpage
# x86 Assembly

- 1 byte = 8 bits.
- On a 32-bit architecture, machine word size is 4 bytes = 32 bits.
- Word size depends on CPU architecture.
- Each hex digit represents 4 bits.

---

Compilation toolchain:

1. Compiler: translates C code to assembly/object code (after preprocessing).
2. Assembler: converts assembly to machine code.
3. Linker: resolves external symbols/libraries and produces an executable.
4. Loader: creates process address space and loads the executable into memory.

---

## C memory layout

- Address space is a large contiguous chunk of byte-addressable memory.

| Segment | Description | Specifics |
|---|---|---|
| Text (Code) [`0x00000000` side] | Machine instructions. | Typically read-only + executable. |
| .rodata | Read-only constants. | String literals and constant globals. |
| Data | Initialized global/static variables. | Example: `int x = 10;` |
| BSS | Uninitialized global/static variables. | Example: `int y;` (zero-initialized at startup). |
| Heap | Dynamic memory. | Grows upward; managed via `malloc`/`free` or `new`/`delete`. |
| (Gap) | Unused region between heap and stack. | Shrinks as heap/stack grow. |
| Stack [`0xFFFFFFFF` side] | Local variables and call frames. | Grows downward toward heap. |

- Stack grows downward, so newer local variables are usually at lower addresses.

## Endianness

- Little-endian stores least-significant byte (LSB) at lower memory address.
- Big-endian stores most-significant byte (MSB) at lower memory address.
- Example value: `0xDEADBEEF`.

Little-endian layout:

| 0x0 | 0x1 | 0x2 | 0x3 |
|---|---|---|---|
| EF | BE | AD | DE |

Big-endian layout:

| 0x0 | 0x1 | 0x2 | 0x3 |
|---|---|---|---|
| DE | AD | BE | EF |

- Network byte order is typically big-endian; x86 hosts are little-endian.

---

## Registers (32-bit x86)

- Each general-purpose register stores one 32-bit value.

1. `eip` (PC RISC) (`rip` 64 bit) (instruction pointer): address of the next instruction to execute.
2. `ebp` (frame pointer) (`sfp` 64 bit): base of current stack frame (higher-address side).
3. `esp` (stack pointer) (`rsp` 64 bit): top of current stack frame (lower-address side).

- Prefix `e` means the 32-bit extended version of older 16-bit registers.

Other general-purpose registers:

1. `eax`: accumulator; arithmetic and return values.
2. `ebx`: base register; general data/addressing use.
3. `ecx`: counter register; loops and shifts.
4. `edx`: data register; used with `eax` in multiply/divide.
5. `esi`: source index for memory/string operations.
6. `edi`: destination index for memory/string operations.

`rep movsb   ; copy byte string from [esi] to [edi]`

Stack operations:

- `push`: decrements `esp` by 4, then stores value at `[esp]`.
- `pop`: loads value from `[esp]`, then increments `esp` by 4.

---

## Function call

Suppose caller `main` calls callee `foo`.

Before call, `esp` points to the top of `main`'s stack frame and `ebp` points to the base of `main`'s stack frame.

1. Arguments are pushed onto the stack.

   - (In many RISC ABIs, function arguments are passed in registers.)
   - Here, `esp` is decremented and arguments are pushed in reverse order.
   - So the first argument gets the lowest address and the last argument gets the highest address.
2. Push old `eip`/`rip` onto the stack so we know where to continue in `main` after returning from `foo`.
3. Update `eip` to point to the start of `foo`.
4. Push old `ebp` (saved frame pointer) onto the stack, because we will create a new call frame for `foo`.
5. Move `ebp` down to point after old `ebp` (that is, to current `esp`). This marks the beginning of the new call frame.
6. Move `esp` down to make space for local variables and other callee state.
7. Execute `foo`.
8. After execution, set `esp = ebp`; this destroys `foo`'s call frame. (`mov %ebp, %esp`)
9. Restore old `ebp`.
10. Restore old `eip`.
11. Pop off arguments from the stack.

We do not need to save `esp` explicitly, because once we destroy the new call frame and remove arguments, `esp` naturally goes back to the caller state.




