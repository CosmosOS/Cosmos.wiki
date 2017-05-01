# X#
[X Sharp documentation](../blob/master/source/XSharp.Compiler/Docs/XSharp.htm)

X# is a low-level programming developed for the [rocessor architecture as a part of Cosmos to make operating system development easier. X# is designed to bring some C-like language syntax to assembly. At the beginning, X# was an aid for debugging services of Cosmos. The X# compiler is an open-source command-line interface program with an atypical architecture. It parses lines of code into tokens and compares them with patterns. Finally, matched X# code patterns are translated to Intel x86 assembly, usually for the NASM Netwide compiler. In first versions, X# operation was mostly 1:1 with assembly code, but hasn't been the reason why the X# compiler was written.

# Syntax 
The syntax of X# is simple. Despite being similar to [(programming language)|C]([C)], X# syntax differs and is stricter.

## Comments 
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L16|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>X# supports only one kind of comment, the C-style single line comment, started with a double forward slash - <code>//</code>.

## Constants 
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L73|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>X# supports the definition of named constants which are declared outside of functions. Defining a numeric constant is similar to [- for instance, <source lang=cpp>const i = 0</source>. Referencing the constant elsewhere requires a <code>#</code> before the name - <code>"#i"</code>, for instance.

*To define a [[String (computer science)|string]([C++]])] constant, single quotes (<code><nowiki>''</nowiki></code>) are used. To use a single quote in a string constant, it must be escaped by placing a backslash before it, as <code>'I\'m so happy'</code>. X# strings are [string|null terminated]([Null-terminated)].
* Hexadecimal constants are prefixed with a dollar sign (<code>$</code>), followed by the constant. (<code>$B8000</code>).
* Decimal constants are not decorated but may not start with <code>0</code>.
* Binary and octal constants aren't supported yet.

## Labels 
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L109|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>Labels in X# are mostly equivalent to labels in other assembly languages. The instruction to jump to a label uses the <code>goto</code> mnemonic, as opposed to the conventional <code>jump</code> or <code>jmp</code> mnemonic.

```cs
CodeLabel1:
    goto CodeLabel2:
```

## Namespaces 
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L36|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>X# program files must begin with a namespace directive. X# lacks a namespace hierarchy, so any directive will change the current namespace until it's changed again or the file ends. Variables or constants in different namespaces may have the same name as the namespace is prefixed to the member's name on assembly output. Namespaces cannot reference each other except through "cheats" using native-assembly-level operations.

```cs
namespace FIRST
// Everything variable or constant name will be prefixed with FIRST and an underscore. Hence the true full name of the below variable
// is FIRST_aVar.
var aVar

namespace SECOND
// It's not a problem to name another variable aVar.  Its true name is SECOND_aVar.
var aVar

namespace FIRST
// This code is now back to the FIRST namespace until the file ends.
```

## Functions 
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L126|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>All X# executive code should be placed in functions defined by the 'function' keyword. Unlike C, X# does not support any formal parameter declaration in the header of the functions, so the conventional parentheses after the function name are omitted. Because line-fixed patterns are specified in syntax implemented in code parser, the opening curly bracket can't be placed on the next line, unlike in many other C-style languages.

```c
function xSharpFunction {
    // function code
}
```

Because X# is a low-level language, there are no stack frames inserted, so by default, there should be the return EIP address on the top of the stack.
X# function calls do contain arguments enclosed in parentheses, unlike in function headers. Arguments passed to functions can be registers, addresses, or constants. These arguments are pushed onto the stack in reverse order. Note that the stack on x86 platforms cannot push or pop one-byte registers.

```c
function xSharpFunction {
    EAX = $10
    anotherFunction(EAX);
    return
}

function anotherFunction {
    //function code
}
```

The <code>return</code> keyword returns execution to the return EIP address saved in the stack.

## Arithmetic and bitwise operations
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L224|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref><ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L255|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>X# can work with three low-level data structures: the [registers|registers]([X86)], the [(abstract data type)|stack]([Stack)] and the [memory|memory]([Computer)], on different ports. The registers are the base of all normal operations for X#. A register can be copied to another by writing <code>DST = SRC</code> as opposed to <code>mov</code> or load/store instructions. Registers can be incremented or decremented just as easily. Arithmetic operations (add, subtract, multiply, divide) are written as <code>dest op src</code> where <code>src</code> is a constant, variable, or register, and <code>dest</code> is both an operand and the location where the result is stored.

Examples of assignment and arithmetic operations are shown below.

```cs
ESI = 12345              // assign 12345 to ESI
EDX = #constantForEDX    // assign #ConstantForEDX to EDX
EAX = EBX                // move EBX to EAX              => mov ebx, eax
EAX--                    // decrement EAX                => dec eax
EAX++                    // increment EAX                => inc eax
EAX + 2                  // add 2 to eax                 => add eax, 2
EAX - $80                // subtract 0x80 from eax       => sub eax, 0x80
BX * CX                  // multiply BX by CX            => mul cx      -- division, multiplication and modulo should preserve registers
CX / BX                  // divide CX by BX              => div bx
CX mod BX                // remainder of CX/BX to BX     => div bx
```

Register shifting and rolling is similar to C.

```cs
DX << 10  // shift left by 10 bits
CX >> 8   // shift right by 8 bits
EAX <~ 6  // rotate left by 6 bits
EAX ~> 4  // rotate right by 4 bits
```

Other bitwise operations are similar to arithmetic operations.

```cs
DL & $08     // perform bitwise AND on DL with 0x08 and store the result in DL
CX | 1       // set the lowest bit of CX to 1 (make it odd)
EAX = ~ECX   // perform bitwise NOT on ECX and store the result in EAX
EAX ^ EAX    // erase EAX by XORing it with itself
```cs

## Stack
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L324|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>Stack manipulation in X# is performed using <code>+</code> and <code>-</code> prefixes, where <code>+</code> pushes a register, value, constant or all registers onto the stack and <code>-</code> pops a value to some register. All constants are pushed on stack as double words, unless stated otherwise (pushing single bytes is not supported).
```cs
+ESI                   // push esi
-EDI                   // pop into edi
+All                   // save all registers   => pushad
-All                   // load all registers   => popad
+$1badboo2             // push 0x1badboo2 on the stack
+$cafe as word         //          \/
+$babe as word         // push 0xcafebabe
+#VideoMemory          // push value of constant VideoMemory
```cs

## Variables
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L88|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>Variables are defined within namespaces (as there are no stack frames, local variables aren't supported) using the <code>var</code> keyword. Arrays can be defined by adding the array's type and size on the end of the declaration. Variables and arrays are zeroed by default. To reference a variable's value, it must be prefixed with a dot. Prefixing that with an <code>@</code> will reference the variable's address.

```cs
namespace XSharpVariables
var zeroVar                      // variable will be assigned zero
var myVar1 = $f000beef           // variable will be assigned 0xf000beef
var someString = 'Hello XSharp!' // variable will be assigned 'Hello XSharp!\0',
var buffer byte[           // variable of size 1024 bytes will be assigned 1024 zero bytes
...
EAX = .myVar1                    // moves value of myVar1 (0xf000beef) to EAX
ESI = @.someString               // moves address of someString to ESI
CL = .someString                 // moves first character of someString ('H') to CL
.zeroVar = EAX                   // assigns zeroVar to value of EAX
```

X# can access an address with a specified offset using square brackets:

```cs
var someString = 'Hello XSharp!' //variable will be assigned to 'Hello XSharp!\0'
...
ESI = @.someString       // load address of someString to ESI
CL = 'B'                 // set CL to 'B' (rewrite 'H' on the start)
CH = ESI[1](1024])              // move second character ('E') from string to CH
ESI[= $00             // end string
//Value of someString will be 'Bell' (or 'Bell\0 XSharp!\0')
```

## Comparison
<ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L267|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref><ref>{{Cite web|url=https://github.com/CosmosOS/Cosmos/blob/master/source/XSharp.Compiler/Docs/XSharp.htm#L277|title=CosmosOS/Cosmos|website=GitHub|language=en|access-date=2017-04-29}}</ref>There are two ways of comparing values: pure comparison and if-comparison.
*Pure comparison leaves the result in FLAGS so it can be used in native assembly or using the <code>if</code> keyword without specifying comparison members.
*If comparison compares two members directly after an <code>if</code> keyword.
Here are two ways of writing a (slow) X# string length (<code>strlen</code>)function:

```cs
// Method 1: using pure comparison
function strlen {
    ESI = ESP[4](4]) // get pointer to string passed as first argument
    ECX ^ ECX    // clear ECX
Loop:
    AL = ESI[get next character
    AL ?= 0      // is it 0? save to FLAGS
    if = return  // if ZF is set, return
    ECX++        // else increment ECX
    goto Loop    // loop...
}

//Way 2: using if
function strlen {
    ESI = ESP[4](ECX]//)    // get pointer to string passed as first argument
    ECX ^ ECX       // clear ECX
Loop:
    AL = ESI[    if AL = 0 return// AL = 0? return
    ECX++
    goto Loop       // loop....
}
```
There are six available comparison operators: <code>< > = <= >= !=</code>. These operators can be used in both comparisons and loops. Note that there's also a [[bitwise AND](ECX])] operator which tests bits:

```cs
AL ?& $80      // test AL MSB
if = return    // if ZF is 0, test instruction resulted in 0 and MSB is not set. 
```