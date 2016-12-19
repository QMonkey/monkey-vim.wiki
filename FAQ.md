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

#### Cannot complete javascript code

If monkey-vim cannot complete javascript code, and the error below occurs

```
RuntimeError: Warning: Unable to detect a .tern-project file in the hierarchy before xxxxx and no global .tern-config file was found. This is required for accurate JavaScript completion. Please see the User Guide for details.
```

You should create ".tern-project" file to your js project root. And then add below config to your ".tern-project" file.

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

For a list of possible plugins, refer [here](http://ternjs.net/doc/manual.html#plugins)