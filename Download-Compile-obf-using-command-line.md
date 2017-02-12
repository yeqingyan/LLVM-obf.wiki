# 1. Download LLVM code from GitHub.

~~~bash
git clone https://github.com/yeqingyan/LLVM-obf.git
cd LLVM-obf
git checkout obf
~~~

# 2. Compile

Go to LLVM source code folder, run the following command to build obf tool.
~~~bash
mkdir cmake-build-debug
cd cmake-build-debug && cmake -DLLVM_ENABLE_FFI=ON ../ 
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

You should be able to run `man obf` too see the manpage.
#3. Obfuscation
The following command shows how to do obfuscation on a sample file.
~~~bash
obf -S --strategy=PC --ndi-ratio=1 -o ndi-test/obf.ll ndi-test/HelloWorld.ll 
cp ndi-interpreter-patch.h include/llvm/
cd cmake-build-debug/ && cmake --build tools/lli -- -j4
cd ..
~~~

#4. Run patched interpreter on obfuscated file
~~~bash
./cmake-build-debug/bin/lli -force-interpreter ndi-test/obf.ll
~~~