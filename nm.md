
local symbol : static 
global symbol: no static 

nm:
t: local symbol
T: global symbol
symbol : memory address
int x: 代表唯一個位置
全域變數都被視為符號
區域變數不是符號不表示一個記憶體位置
只要是symbol就是記憶體位置

B: int i;
b: static int i;
D: int i = 1;
d: static int i = 1;//非0

t: local symbol (function)
B|b: zero (un-initialized)
D|d: non-zero (initialized)

local v + static ==> call frame (OS View: global stack)
Local variable:
  call stack : int i; (it's variable, not symbol)
  call stack frame (registers): static int i; (it's symbol)

