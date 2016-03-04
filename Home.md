# FAQ

#### YouCompleteMe无法补全某些C/C++头文件

需要对~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py文件进行配置。
在.ycm_extra_conf.py的flags数组中加入头文件对应的全路径。例如：

```python
'-isystem',
'/usr/include',
'-isystem',
'/usr/include/c++/4.8'
```
