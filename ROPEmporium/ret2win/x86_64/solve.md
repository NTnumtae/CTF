## Information
First we need to get the basic information of the file and security list by using `file` and `pwn checksec`. 

```
└─$ file ret2win      
ret2win: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=19abc0b3bb228157af55b8e16af7316d54ab0597, not stripped

└─$ pwn checksec ret2win      
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    Stripped:   No
``` 
## Exploit
Let's see what the program does by running it.
```
└─$ ./ret2win      
ret2win by ROP Emporium
x86_64

For my first trick, I will attempt to fit 56 bytes of user input into 32 bytes of stack buffer!
What could possibly go wrong?
You there, may I have your input please? And don't worry about null bytes, we're using read()!

> 
```

It printed the strings and waited for the ouput.

Next, reverse the program with `ghidra`.
- `main` function.

![main function](./images/main.png)

- `pwnme` function. We can noticed something from this function. There is a `local_28[32]` buffer but the program do input 0x38 bytes(56 bytes) into that buffer. There is `No canary found` so it means buffer overflow can be performed without needing to leak canary.

![pwnme function](./images/pwnme.png)

There is another suspicous function named `ret2win` that can be seen on the left panel in Symbol Tree in Functions.

![Functions list](./images/function.png)

- `ret2win` function.

![ret2win function](./images/ret2win.png)

From ret2win() we can see that it called `system("/bin/cat flag.txt");` which will give us a flag. Our goal is to reach this function.

To do a buffer overflow to overwrite `saved rip` with the address of `ret2win` we have to find how many bytes far from the start of buffer to reach saved rip and the address of `ret2win()`. We can do this in `gdb`.

```
└─$ gdb ./ret2win
pwndbg> info function
All defined functions:
0x0000000000400756  ret2win

pwndbg> cyclic 56
aaaaaaaabaaaaaaacaaaaaaadaaaaaaaeaaaaaaafaaaaaaagaaaaaaa
pwndbg> r

───────────────────────────────────[ REGISTERS / show-flags off / show-compact-regs off ]────────────────────────────────────
 RSP  0x7fffffffda18 ◂— 0x6161616161616166 ('faaaaaaa')

pwndbg> cyclic -l faaaaaaa
Finding cyclic pattern of 8 bytes: b'faaaaaaa' (hex: 0x6661616161616161)
Found at offset 40
```
This means we need 40 bytes to reach `saved rip`.
Let's construct exploit script and run it. After run to exploit script the stack will looks like this.

![stack](./images/stack.jpg)

And here is the result.
`python exploit.py`

![pwn!!!](./images/pwn.png)

Note: I put `ret` before `ret2win` because `segfault` occur when system was called when stack not aligned. This is about 0x86_64 stack alignment(movabs) issue.
