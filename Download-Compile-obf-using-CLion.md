Welcome to the LLVM-obf wiki!
# 1. Download llvm code from github.

~~~bash
git clone https://github.com/yeqingyan/LLVM-obf.git
cd LLVM-obf
git checkout obf
~~~

# 2. Do obfuscation

Open Clion(version 2016.3.2), click “Open project”, select llvm folder, click “OK”.

Wait for CLion to finish building symbol.

Click “Run->Edit Configurations”, make sure the ”Working directory” of these applications set to llvm source code folder.
*obf-analysisonly
*obf-llvmIR-programCounter
*obf-llvmIR-marker
*obf-llvmIR-hybrid
*obf-llvmIR-multipleFiles-programCounter
*obf-bitcode-programCounter
*lli-llvmIR
*lli-bitcode

Select any application start with “obf-” on the upper-right corner of CLion.  ![](https://github.com/yeqingyan/LLVM-obf/blob/obf/tools/obf/docs/obfuscation.png)  
Then click run. ![](https://github.com/yeqingyan/LLVM-obf/blob/obf/tools/obf/docs/run.png)

# 3. Run obfuscated file
After that, copy generated patch file to LLVM folder.

~~~bash
cp LLVM_SOURCE_PATH/ndi-interpreter-patch.h LLVM_SOURCE_PATH/include/llvm/
~~~

Select “lli-llvmIR” or “lli-bitcode” on the upper-right corner of CLion. ![](https://github.com/yeqingyan/LLVM-obf/blob/obf/tools/obf/docs/lli.png)  

Then click run. ![](https://github.com/yeqingyan/LLVM-obf/blob/obf/tools/obf/docs/run.png)
