\clearpage
# Mitigating memory attacks

1. Use a memory-safe language: Python, Go, Java, Rust, etc.
2. Write memory-safe code:

    - Use safer libraries (for example bounded-copy functions) instead of unsafe ones.
    - Use defensive programming and explicit checks (lengths, nulls, ranges).
3. Build secure software:

    - Use runtime/tooling checks so bugs fail safely (controlled crash).
    - Fuzz testing.
    - Valgrind/sanitizers for memory bugs.
    - GDB for debugging.
4. Exploit mitigations:

    - If forced to use memory-unsafe languages, apply hardening so common exploits fail.
    - This is defense in depth, not complete defense.

## Non-executable pages

### Mitigation

- Buffer overflow can let attacker execute shellcode placed on stack.
- Make selected memory pages non-executable.
- So `eip` should not point into non-executable pages.
- Many systems use W^X-style policy for important regions (not writable and executable together).
- If NX bit is present/enforced, those pages cannot be executed.

### Subverting

1. Return-to-libc:

   - NX does not stop reuse of already executable code pages.
   - Attacker overwrites return address with address of imported libc function.
   - Say `execv`, that requires argument to be passed. So, the attacker can place, say `/bin/sh` on the stack, in such a way that when `execv` is called, it looks up on the stack to get its arguments, and finds, `/bin/sh`. Hence is able to execute code!. Since we put the argument on the stack, it is anyways non executable.
   - So code is not injected; existing code is reused with attacker-controlled arguments.

2. Return-oriented programming (ROP):

   - Gadget: short instruction sequence already in memory, usually ending in `ret` (These need not be functions).
   - Attacker chains gadget return addresses to produce desired behavior.
   - The idea is to write a chain of return addresses at `eip` to achieve the behaviour we want by constantly jumping between gadgets, and executing what we want! 
   - Each return address points to another gadget. 
   - In a big enough codebase, many such useful gadgets can exist and we can have ROP based attacks.

## StackShield

- Designed to keep return addresses untampered.
- It is designed to protect programs from stack based buffer overflow attacks.

### Global return stack

- On function start, StackShield copies return address to a protected global return stack.
- On function return, value from protected copy is used instead of possibly corrupted stack copy.
- This ensures that even if attacker did a buffer overflow, the program will return to the correct location.

### Return-range check

- Legitimate returns should land in code/text segment.
- If return address is outside allowed range, terminate.

### Function pointer protection

- Function pointers store callable code addresses.
- Attackers may overwrite them to hijack control flow.
- StackShield adds a check that ensures function pointer targets valid code/text segment addresses.

## Stack canaries / StackGuard

Canary: A small noisy bird used back in the old days by miners, to check for toxic gas build up in the mines. They send in the canary first (not expected to survive), and if it dies, then, that technically saves the lives of the miners. It is a sacrificial animal

### Mitigation

- Compiler inserts canary value (dummy and known value) between local buffers and saved control data.
- This value is not expected to change as the function never uses it. On return, canary is checked.
- Mismatch indicates something bad has happened such as a buffer overflow; program aborts before dangerous return.
- Helps because linear overflows that reach saved `eip` usually corrupt canary first.
- Canary is placed below local vars and above saved `ebp`/return-control region.
- Canary is typically randomized per process run. So even if one of the canary leaks, the next time the program is executed, this canary will be different.
- Some designs include a leading null byte (`\x00`) to interfere with unsafe string-copy overflows.
- In such designs, effective brute-force entropy may be reduced (for example ~24 bits on 32-bit values).
- Within a single run, many stack frames/functions may see the same process canary value.

### Subverting

- Does not stop non-stack attacks (for example heap smashing).
- Do not stop attacker from overwriting other local variables. Stack canaries only stop attacker from overwriting in some other call frame.
- Fails to help against exploits that allow writes to non consecutive parts of the memory.
- Leak-the-canary attack:

  - Use info leak (for example format string) to read canary.
  - Then send second payload containing correct canary + forged return address.
- Guess-the-canary attack:

  - If entropy is low and retries are feasible (canary remains constant, and does not change across runs), brute force can eventually work.

## Pointer Authentication

### Mitigation

- Modern machines, are 64 bit, so useable address space is 2^64 = 18 exabytes. But our modern cpu, may have just 4 TB of address space, so that is 42 bits are needed to address all its usable memory. Now, 22 bits are left unused (always 0).
- These unused bits can store a canary, or better termed as PAC (pointer authentication codes). 
- Eg. Say, address space is addressable by 40 bits, so top 24 bits (3 bytes) are always 0. The compiler wil place a 3 byte value generated using $f(key, 40\_bit\_address)$ and store it in first 3 bytes, then push it onto the stack. When cpu sees this address, it will compute $f(key, 40\_bit\_address)$, and match it with first three bytes. If success then all is ok, and first three bytes will be restored to 0, and execute.
- If fail, that indicates tampering, and we can safely crash.
- It is the CPU;s job to check and add the PAC.
- This can prevent an attacker who can write to non consecutive memory as well.

### Subverting

- If the PAC is deterministic and is independent of the address, then, the attacker can just overflow the LSBs of addresses, leaving the PAC intact.
- If there is some other vulnerability that allows the attacker to trick the program to generate a valid pointer.
- If attacker gets access to the secret key stored in CPU to generate the PAC.

## Address Space Layout Randomization (ASLR)

### Mitigation

- With ASLR every time the program runs, the beginning of each section of memory (code, data, stack, heap) is randomly chosen.
- For any library imports, their starting addresses are also randomly chosen.
- This prevents [randomizing stack]: stack smashing, [randominising heap]: heap smashing, [randomizing code]: `ret to libc` and ROP chain attacks.
- Constraint: the section boundary must lie at a page boundary.

### Subverting

1. Guess the address

    - Due to address constraints, for a 32 bit system, there is only 16 bits of entropy for address randomization. 
    - So attacker can do roughly 2^16 tries and be able to succeed at least once.
    - Assuming each try takes say 1 sec, then its feasible but if each crash causes exponential cooldown then it might be infeasible.
2. Leak the address:

    - ASLR only changes the start address, it does not change the relative address. If the attacker is able to dump the addresses of the stack, say using a format string vulnerability, then relative to that absolute address attacker can try to determine absolute address of other parts of memory.

## Synergistic protection

- We combine a lot of mitigations, which force attacker to find multiple vulnerabilities.
- One mitigation helps strengthen another mitigation

