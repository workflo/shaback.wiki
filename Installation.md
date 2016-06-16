# Dependencies

## Debian

    sudo apt-get install -y cmake g++ libssl-dev libz-dev liblua5.1-dev \
         libgdbm-dev libbz2-dev liblzma-dev libncurses-dev git

    # Optionally:
    sudo apt-get install liblzma-dev

## MacOS X

You need to install XCode and [MacPorts](http://www.macports.org/) first.

	sudo port install cmake lua gdbm openssl zlib bzip2 ncurses

# Build from source

        git clone https://github.com/workflo/shaback.git
	cd shaback/src
	cmake .
	make
	sudo make install

# Windows

Building shaback on Windows is still work in progress. But the following setup looks quite promising:

- Visual Studio C++ (Express) 2010: https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx
- git: http://msysgit.github.io/
- Lua: http://code.google.com/p/luaforwindows/downloads/list
- ZLib: http://gnuwin32.sourceforge.net/packages/zlib.htm
- GDBM: http://gnuwin32.sourceforge.net/packages/gdbm.htm
- openssl: http://www.slproweb.com/products/Win32OpenSSL.html
