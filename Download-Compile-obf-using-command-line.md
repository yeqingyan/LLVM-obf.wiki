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
cd ..
~~~

Then install the obf tool and man page, for OSX, run the following command:
~~~
./install_obf_osx.sh 
~~~

For Unix/Linux, run the following command:
~~~
sudo ./install_obf_unix.sh
~~~

