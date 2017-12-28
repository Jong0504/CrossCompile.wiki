`全域變數都被視為符號`
`區域變數不是符號不表示一個記憶體位置`
`只要是symbol就是記憶體位置`


local symbol : static 
global symbol: no static 

nm:
t: local symbol
T: global symbol
symbol : memory address
int x: 代表唯一個位置



//global variable:
B: int i;
b: static int i;
D: int i = 1;
d: static int i = 1;//非0

T|t: global/local symbol (function)
B|b: zero (un-initialized)
D|d: non-zero (initialized)

//Local variable:
local v + static ==> call frame (OS View: global stack)
Local variable:
  call stack : int i; (it's variable, not symbol)
  call stack frame (registers): static int i; (it's symbol)

ps:
avoid to use the BSS section 
- un-initialized symbols
- static int i = -1; //Assign value to i avoid put to bss section
- why:
  - OS need to do additional task to process this variable
  - fork: BSS Section need to copy


process A                            process A'
text   --> copy-->                      text
data   --> cow(copy on write) -->       data
bss    --> copy-->                      bss



Preface:
1. how to write GNU C
1. how to implement ld-linux
1. gcc 
   -f : -fomit-frame-pointer--> don't put function pointer to register
        -fno-zero-initialized-in-bss : put un-initialized variable from bss to data section
        -fzero-initialized-in-bss
   -m : machine related command

   crt(C-runtime),gcc-lib


two categorizes:
mmu vs no mmu
crt1.o    crt0.o     

crt1.o->crti.o->crtbegin.o->hello.o->crtend.o->crtn.o

gcc compile
gcc linker (link crt1.o->crtn.o)


CRT          gcc-lib
crt1.o
crti.o
             crtbegin.o (init section)
hello.o
             crtend.o  (fini section)
crtn.o

* GNU C
* ld-linux
* gcc
* * -f -m
* * crt(C-runtime),gcc-lib
* * GCC SSA
* Linker script
* Linux thread: NPTL, LinuxThreads


espressif
ENTRY : 
SECTIONS:

sysv abi
* system V - general
* arm eabi - for arm
* riscv 

emscripten and openrisc LLVM
linkit 7697

javascript
jerryscript virtual machine
mcu


-pedantic: gcc use standard c rule to compile code

int my_ISR __attribute__ ((interrupt(IRQ)));
: for bootloader


weak:
http://swaywang.blogspot.tw/2011/10/strong-symbol-and-weak-symbol.html


arm-eabi-gcc gnu toolchain
glibc
-mchp
-march
gnu tool-chain
eabi tool-chain

https://www.mentor.com/embedded-software/sourcery-tools/sourcery-codebench/overview
