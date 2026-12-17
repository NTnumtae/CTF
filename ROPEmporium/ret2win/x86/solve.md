## Information
First, we have to know about basic information about this binary by using `file` and `pwn checksec`
```
└─$ file ret2win32    
ret2win32: ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=e1596c11f85b3ed0881193fe40783e1da685b851, not stripped

└─$ pwn checksec ret2win32 
    Arch:       i386-32-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x8048000)
    Stripped:   No
```
## Exploit
Let's see how the program behave by running it. You'll see that it print some strings and wait for input.
```
└─$ ./ret2win32 
ret2win by ROP Emporium
x86

For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!
What could possibly go wrong?
You there, may I have your input please? And don't worry about null bytes, we're using read()!

> 
```
Let's see how the program was constructed by reverse it using `ghidra`.
- `main` function.

![main function](./images/main.png)

- `pwnme` function. This function was called by main. It contain `local_2c[40]` buffer but it read the input into this buffer by 0x38(56) bytes. This program has `No canary found` so buffer overflow without needing to leak canary can be performed.

![pwnme function](./images/pwnme.png)

There is another function named `ret2win` that can be seen on the left panel in Symbol Tree under Functions.

![functions](./images/functions.png)

- `ret2win` functions. This function called `system("/bin/cat flag.txt")` which is our main target to reach this function to get the flag.

![ret2win function](./images/ret2win.png)

To perform buffer overflow, we have to know 2 things

- `ret2win` function address. Noted that this address value was not changed due to `No PIE`.
- how many bytes from the start of `local_2c` to reach `saved eip`

We can use `gdb` to find the answer for this two question.
```
pwndbg> info functions
All defined functions:
0x0804862c  ret2win

pwndbg> cyclic 56
aaaabaaacaaadaaaeaaafaaagaaahaaaiaaajaaakaaalaaamaaanaaa
pwndbg> r
ret2win by ROP Emporium
x86

For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!
What could possibly go wrong?
You there, may I have your input please? And don't worry about null bytes, we're using read()!

> aaaabaaacaaadaaaeaaafaaagaaahaaaiaaajaaakaaalaaamaaanaaa

Program received signal SIGSEGV, Segmentation fault.
───────────────────────────────────[ REGISTERS / show-flags off / show-compact-regs off ]────────────────────────────────────
 EIP  0x6161616c ('laaa')
pwndbg> cyclic -l laaa
Finding cyclic pattern of 4 bytes: b'laaa' (hex: 0x6c616161)
Found at offset 44
```
From this we know that
- `ret2win` address is 0x0804862c
- `44 bytes` needed to reach `saved eip`

Let's construct the exploit script and run it. After run the exploit script the stack will looks like this.

![stack](./images/stack.jpg)

And the result is here.

![result](./images/result.png)
