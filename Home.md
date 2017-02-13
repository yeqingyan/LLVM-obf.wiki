# LLVM IR/Bitcode Obfuscator
[ Guide to compile/run obf using CLion.](https://github.com/yeqingyan/LLVM-obf/wiki/Download-Compile-obf-using-CLion)  
[Guide to compile/run obf using command line.](https://github.com/yeqingyan/LLVM-obf/wiki/Download-Compile-obf-using-command-line)


# 1. Introduction
This tool obfuscates LLVM instructions into Non-Deterministic Instructions(NDI).

Most LLVM instructions have signature consist of their return type and operands type. We call these instructions potential NDI instructions, meaning these instructions can be obfuscated by our tool. For example, LLVM instruction:

~~~
add i32 %a, %b 
~~~
has the following signature.

~~~
i32(i32, i32)
~~~

Generally, an LLVM instruction can be represented by their signature as:

~~~
ReturnType(Operand1Type, Operand2Type)
~~~

Our tool can create a new kind of instruction to represent the instructions have the same signature. This new kind of instruction can only be interpreted at the run-time. We call it non-deterministic instruction(NDI). For example, consider the following LLVM IR instructions:

~~~
  %1 = add i32 %c, 1
  %2 = call i32 @_Z3fooii(i32 1, i32 2)
~~~
These instruction have the same signatures:

~~~
i32(i32, i32)
~~~

After obfuscation, our tool will obfuscate the instructions above into following instructions.

~~~
  %1 = ndi i32, i32 %c, i32 1
  %2 = ndi i32, i32 1, i32 2
~~~
The interpreter needs context information to interpret these ndi instructions at run-time.

# 2. NDI Types
The NDI instruction can obfuscate both unary/binary instructions. There are four types of NDI instruction, which are used under different condition/strategies.

## 1. Unary NDI using program counter 
~~~
ndi 1, ReturnType, Operand0Type, Operand0
~~~
## 2. Binary NDI using program counter
~~~
ndi 2, ReturnType, Operand0Type, Operand0, Operand1Type, Operand1
~~~
## 3. Unary NDI using marker function
~~~
ndi 3, ReturnType, Operand0Type, Operand0, MarkerType, MarkerValue
~~~
## 4. Binary NDI using marker function
~~~
ndi 4, ReturnType, Operand0Type, Operand0, Operand1Type, Operand1, MarkerType, MarkerValue
~~~

# 3. Obfuscation Strategies
Our tool supports 3 different strategies to interpret NDI instructions.

## 3.1 Program Counter

Each instruction belongs to a basic block, the program counter is the instruction's index in the basic block's instruction list. The interpreter can use the NDI instruction's program counter to find out the original instruction.

The obfuscator will try to obfuscate all instructions by default. A user can use "-ndi-ratio OBFUSCATE_PERCENTAGE" option to change the behavior, for example, following command will try to obfuscate 50% of potential NDI instruction into NDI instruction. The OBFUSCATE_PERCENTAGE must between 0 to 1.

~~~bash
obf -S ./ndi-test/HelloWorld.ll -o ./ndi-test/obf.ll --strategy=PC --ndi-ratio=0.5
~~~

## 3.2 Marker

Marker is another way to interpret the NDI instruction. We provide two marker functions work like assertion. Obfuscation tool will try to obfuscate the first obfuscatable instruction after the function call to the marker function.

To use marker strategy, user must add one or both marker function to their source code.

~~~cpp
// Assert variable x in range [from, to](From and to both include).
void assertInterval(int x, int from, int to) __attribute__((nothrow));
void assertInterval(int x, int from, int to) {
  assert(( x >= from ) && ( x <= to ));
  return;
}

// Assert variable x equal to variable v.
void assertEqual(int x, int v) __attribute__((nothrow));
void assertEqual(int x, int v) {
  assert(( x == v ));
  return;
}
~~~

These two marker functions work like assertion, make sure this function has "nothrow" attribute and all parameters are integers. Then call these marker function before the instruction you want to get obfuscated. For example,

~~~cpp
int foo(int a, float b) {
    assertInterval(a, 5, 10);   // make sure a is betweem 5 and 10.
    //...
}
~~~

## 3.3 Hybrid

The hybrid strategy will use both program counter and marker strategies to obfuscate the instruction.

# 4 How to use this Obfuscator
## 4.1 Obfuscate the code
First, following the guide in Wiki page to download/compile the obfuscator. 

If you are using program counter strategy, just call the obfuscator directly, for example, the following command will obfuscate HelloWorld.ll to obf.ll, using program counter, and the tool will try to obfuscate 50% of all potential ndi instructions.

~~~bash
obf -S ./ndi-test/HelloWorld.ll -o ./ndi-test/obf.ll --strategy=PC --ndi-ratio=0.5
~~~

You can also obfuscate multiple files in a directory, the following code will obfuscate all LLVM IR/bitcode files under folder ./ndi-test/box2d-project and output a single obfuscated file obf.ll, using program counter and try to obfuscate all potential NDI instructions.

~~~bash
-S ./ndi-test/box2d-project -o ./ndi-test/obf.ll --strategy=PC --ndi-ratio=1
~~~

By having "-S" option, the output will be LLVM IR format, without "-S" option the output will be the bitcode format.

To use marker strategy, add marker function and function calls according to marker strategy, then call the following command to obfuscate to code. Please note, if user is using marker strategy, do not add the --ndi-ratio option.

~~~bash
-S ./ndi-test/HelloWorld.ll -o ./ndi-test/obf.ll --strategy=MARKER
~~~

## 4.2 Patch the interpreter
The obfuscated file needs to be interpreted by the lli tool in LLVM. 
After obfuscation, a patch file called "ndi-interpreter-patch.h" will be created under the current folder. Copy this file to source folder ./include/llvm/, replace the default empty ndi-interpreter-patch.h. This patch file will guide lli to interpret the NDI instruction. 

After copied the ndi-interpreter-patch.h, recompile the lli tool. Then run lli with "-force-interpreter" option to execute the obfuscated file.

~~~bash
lli -force-interpreter ./ndi-test/obf.ll
~~~

# 5 How to generate ll/bc files from source code
The inputs of the obfuscator should be either LLVM IR(.ll) or bitcode (.bc) format, it require us to do some modification to our normal compile process. For example, consider we compile a c++ project.

~~~
Project/
|  test.cpp
|  main.cpp
~~~

To compile this project, we need to generate object files first then link them into binary.

~~~bash
clang++ -o test.o -c test.cpp 
clang++ -o main.o -c main.cpp
clang++ -o test test.o main.o
~~~ 

In order to generate LLVM IR or bitcode format instead of binary/object formats. We need to let clang++ generate LLVM IR/bitcode files instead of object files. The following command doing this, remove the -S option if you want the bitcode format. After that you can use obf tool to do the obfuscation, the obf tool will link these files and output a single file.

~~~bash
clang++ -S -emit-llvm -o test.ll -c test.cpp
clang++ -S -emit-llvm -o main.ll -c main.cpp
~~~ 