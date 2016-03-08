#### YouCompleteMe无法补全某些C/C++头文件

需要对~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py文件进行配置。
在.ycm_extra_conf.py的flags数组中加入头文件对应的全路径。例如：

```python
'-isystem',
'/usr/include',
'-isystem',
'/usr/include/c++/4.8'
```

#### YouCompleteMe编译时，加上“--system-libclang”参数会报错

安装了clang后，如果出现以下错误，

```
CMake Error: The following variables are used in this project, but they are set to NOTFOUND.
Please set them or make sure they are set and tested correctly in the CMake files:
TEMP
    linked by target "ycm_core" in directory /Users/joe/.vim/bundle/YouCompleteMe/cpp/ycm

-- Configuring incomplete, errors occurred!
```

请执行以下命令：

```sh
# Ubuntu (x取决于clang版本)
cd /usr/lib/llvm-3.x/lib/ && sudo ln -s libclang.so.1 libclang.so

# OpenSUSE (x取决于clang版本)
cd /usr/lib64/ && sudo ln -s libclang.so.3.x libclang.so
```

#### Javascript代码补全

TODO

#### Eclim代码补全

TODO