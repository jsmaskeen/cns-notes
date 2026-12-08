\clearpage
# Memory Safety Vulnerabilities

## Buffer overflow

- Buffer overflow exploits missing bounds checks for arrays/pointers.

```c
char buf[8];
int authenticated = 0;

void vulnerable() {
    gets(buf);
}
```

- `gets()` reads as many bytes as the user provides and can write beyond `buf`.
- Attacker can overwrite parts of memory at a higher address than `buf`
- In this example, `buf` and `authenticated` are globals (data segment).
- In data segment, variables are stored in the order they are declared
- If overflow reaches `authenticated` and writes any non-zero byte, `authenticated` flag can be bypassed.

## Stack smashing

```c
void vulnerable() {
    char buf[8];
    gets(buf);
}
```

- For this local-buffer case, `buf` is on stack.
- Above `buf` (higher addresses) are saved `ebp` and saved return address. (`eip`)
- Input longer than 8 bytes can overwrite both.
- If attacker controls saved return address, control flow can be hijacked.

Note:

- User input is written from lower addresses to higher addresses in this layout.

Example payload (little-endian):

`AAAAAAAAAAAA\xef\xbe\xad\xde`

- First 8 `A`s fill `buf`.
- Next 4 `A`s overwrite saved `ebp`.
- Final 4 bytes overwrite saved return address with `0xDEADBEEF`.

If attacker wants shellcode execution:

- If shellcode fits before return address overwrite:

  - payload pattern: `[shellcode] + [padding for saved ebp] + [address of buf]`
- If shellcode is larger:

  - payload pattern: `[padding up to return address] + [address into payload (saved eip+4)] + [NOP sled] + [shellcode]`

### NOP sled

- Exact memory address is often uncertain.
- Use many `NOP` bytes before shellcode.
- NOPs simply advance the `eip`.
- Return into sled; CPU slides through NOPs into shellcode.

## Format string vulnerability

```c
void vuln() {
    char buf[8];
    if (fgets(buf, sizeof(buf), stdin) == NULL)
        return;
    printf(buf);
}
```

- `printf(buf)` treats attacker input as format string.
- This can leak stack data or write memory.

Stack diagram:

```
higher addr
    eip of caller of vuln
    ebp of caller of vuln
----
    buf [next 4 bytes]
    buf [first 4 bytes]
    [pointer to buf] [format string argument to printf]
    eip of vuln
    ebp of vuln
----
    printf local vars (if any)
lower addr
```

When `printf` executes, it looks above caller `eip` (`eip+4`) for its format-string argument, then keeps reading further stack slots (`eip+8`, etc.) for additional arguments required by `%` specifiers.

Ideally (safe usage shape):

```
z
y
x
[pointer to "x is %d, y is %d and z is %d"]
eip of caller of printf
ebp of caller of printf
----
printf local vars (if any)
```

As long as `printf()` receives the expected arguments for the format string, behavior is fine.

Safe form for user input printing:

- `printf("%s", buf);`

Various useful string format specifiers:

1. `%s` -> Treat the argument as an address and print the string at that address up to the first null byte.
2. `%n` -> Treat the argument as an address and write the number of characters printed so far to that address.

    - It can also write to memory. `int x; printf("hello%n",&x)`; This will 5 to x, as hello is 5 character long.
    - `%hhn` can write a 1 byte character.
3. `%c` -> Treat the argument as a value and print it as a character.
4. `%x` -> Read the next stack value and print it in hex.
5. `%[b]u` -> Print `[b]` bytes-worth formatting width from the argument context (class shorthand notation).

## Integer conversion vulnerabilities

```c
char buf[8];
void vulnerable() {
    int len = read_int_from_network();
    char *p = read_string_from_network();
    if (len > 8) return;
    memcpy(buf, p, len);
}
```

Definition of memcpy:

- `void *memcpy(void *dest, const void *src, size_t n);`
- `size_t` is unsigned.

Issue:

- If `len < 0`, check `len > 8` passes.
- Then implicit cast to unsigned `size_t` wraps to a huge value.
- Result: large copy and overflow.

```c
void vulnerable() {
    size_t len;
    char *buf;
    len = read_int_from_network();
    buf = malloc(len + 5);
    read(fd, buf, len);
}
```

- If `len = 0xFFFFFFFF`, then `len + 5` overflows to small value.
- Program allocates small buffer but reads huge input.

## Off-by-one vulnerability

```c
void vulnerable(void) {
    char buf[12];
    fread(buf, 13, 1, stdin); // reads 13 bytes into buf
}

int main(void) {
    vulnerable();
    return 0;
}
```

Stack intuition:

```
saved return addr (eip) of main
saved frame ptr (ebp) of main
    [ef be ad de]  <- return target area
------
buf[8..11]
buf[4..7]
buf[0..3]
```

- One-byte overflow can corrupt least-significant byte of saved `ebp`.
- `vulnerable()` may return normally.
- Later, when caller (`main()`) returns, corrupted frame pointer can redirect stack restoration [`esp` will be set to our corrupted `ebp`].
- Then return address (`eip`) is fetched from above our corrupted ebp. Hence the attacker controls the return address.

## Other memory safety violations

- Use-after-free.
- Double free. (Once freed, the mem may be allocated to some other object, and calling free on the old pointer again can free this new objects part of memory.)
- Function pointer overwrite.
- `longjmp`-related state corruption and environment manipulation.

## Heartbleed

- Heartbleed was a bug in OpenSSL heartbeat processing.
- Server trusted client-provided heartbeat length.

Normal:

```
client: length=4, BIRD, echo it
server: BIRD
```

Bug case:

```
client: length=500, BIRD, echo it
server: BIRD_SOME_GARBAGE_DATA_IN_RAM
```

- Here the issue was the server trusted the length sent by the client.
- This leaked sensitive memory: credentials, tokens, and sometimes keys.

