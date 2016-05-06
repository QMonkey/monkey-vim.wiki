### 1.Install dependences
```bash
sudo zypper install python-devel \
                    python3-devel \
                    ruby-devel \
                    lua-devel \
                    gtk2-devel \
                    xorg-x11-devel
```

### 2. Compile and install
```bash
./configure --with-features=huge \
            --enable-gui=gtk2 \
            --enable-multibyte \
            --enable-luainterp=yes \
            --enable-pythoninterp=yes \
            --enable-python3interp=yes \
            --enable-rubyinterp=yes \
            --enable-perlinterp=yes \
            --enable-cscope
make
sudo make install
```