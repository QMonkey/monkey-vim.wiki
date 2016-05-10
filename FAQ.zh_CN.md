#### YouCompleteMe无法补全某些C/C++头文件

需要对~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py文件进行配置。
在.ycm_extra_conf.py的flags数组中加入头文件对应的全路径。例如：

```python
'-isystem',
'/usr/include',
'-isystem',
'/usr/include/c++/4.8'
```

#### Javascript代码无法自动补全

Javascript代码无法自动补全，并提示以下错误：

```
RuntimeError: Warning: Unable to detect a .tern-project file in the hierarchy before xxxxx and no global .tern-config file was found. This is required for accurate JavaScript completion. Please see the User Guide for details.
```

解决方法：在js项目根目录，创建文件.tern-project，内容如下（根据需要进行相应调整）：

```json
{
    "ecmaVersion": 6,
    "libs": [
        "browser",
        "jquery",
        "underscore"
    ],
    "loadEagerly": [
        "path/to/your/js/**/*.js"
    ],
    "dontLoad": [
        "path/to/your/js/**/*.js"
    ],
    "plugins": {
        "complete_strings": {},
        "node": {},
        "angular": {},
        "requirejs": {
            "baseURL": "./",
            "paths": {}
        },
        "modules": {},
        "es_modules": {},
        "doc_comment": {
            "fullDocs": true
        }
    }
}
```

更多plugins选项，请参考[这里](http://ternjs.net/doc/manual.html#plugins)