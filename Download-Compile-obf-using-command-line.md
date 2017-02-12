# 1. Download llvm code from github.

~~~bash
git clone https://github.com/yeqingyan/LLVM-obf.git
cd LLVM-obf
git checkout obf
~~~

# 2. Compile

Go to LLVM source code folder, run the following command to build obf tool.
~~~bash
mkdir cmake-build-debug
cd cmake-build-debug
cmake ../
cmake --build tools/obf/ -- -j4
~~~