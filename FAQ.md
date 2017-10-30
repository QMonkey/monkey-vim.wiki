#### Vim colors not working properly in terminal

Please add below shell code to your "~/.bashrc" file.
```bash
export TERM=xterm-256color
```

#### YouCompleteMe cannot complete some standard C/C++ headers

You need to add full paths of your headers to your "~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py" file.
For example:

```python
'-isystem',
'/usr/include',
'-isystem',
'/usr/include/c++/4.8'
```