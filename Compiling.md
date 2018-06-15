## Dependencies
See the [README](/jaagr/polybar/#dependencies) for a general list of dependencies.
### apt-get
~~~ sh
# Required
cmake
cmake-data
libcairo2-dev
libxcb1-dev
libxcb-ewmh-dev
libxcb-icccm4-dev
libxcb-image0-dev
libxcb-randr0-dev
libxcb-util0-dev
pkg-config
python-xcbgen
xcb-proto

# Enables support for getting values from the X resource db
libxcb-xrm-dev

# Enables support for the `cursor-click` and `cursor-scroll` settings
libxcb-cursor-dev

# Enables the internal xkeyboard module
libxcb-xkb-dev

# Enables the internal i3 module
i3-wm
libjsoncpp-dev

# Enables the internal volume module
libasound2-dev

# Enables the internal pulseaudio module
libpulse-dev

# Enables the internal mpd module
libmpdclient-dev

# Enables the internal network module
libiw-dev

# Enables the internal github module
libcurl4-openssl-dev (or libcurlpp-dev)
~~~

~~~ sh
sudo apt install cmake cmake-data libcairo2-dev libxcb1-dev libxcb-ewmh-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-randr0-dev libxcb-util0-dev libxcb-xkb-dev pkg-config python-xcbgen xcb-proto libxcb-xrm-dev i3-wm libjsoncpp-dev libasound2-dev libpulse-dev libmpdclient-dev libiw-dev libcurl4-openssl-dev libxcb-cursor-dev
~~~

#### Version Mismatch between `xcb-proto` and `libxcb-randr0-dev`
As was discovered in [#644](https://github.com/jaagr/polybar/issues/644), when using Ubuntu 17.04 (and possibly others), The `xcb-proto` version does not match the version of the `libxcb-*` packages, especially `libxcb-randr0-dev`. This creates problems with the header files. If you get the following or a similar compiler error, this fix may be for you:
~~~
lib/xpp/include/xpp/proto/randr.hpp:3026:42: error: use of undeclared identifier 'xcb_randr_get_monitors_reply'; did you mean 'xcb_randr_get_providers_reply'?
~~~
To fix this you will need to downgrade to `xcb-proto` to version `1.11-1`, I didn't have any luck with using `apt` to downgrade, so I grabbed the source files from [launchpad](https://launchpad.net/ubuntu/+source/xcb-proto/1.11-1) and compiled from source.
You have to get both `xcb-proto_1.11.orig.tar.gz` and `xcb-proto_1.11-1.diff.gz`.

Now remove the already installed `xcb-proto` package and run the following command inside the folder where you downloaded the files to. This will compile `xcb-proto-1.11-1` and install it on your system.
~~~bash
tar -xzvf xcb-proto_1.11.orig.tar.gz
gzip -d xcb-proto_1.11-1.diff.gz
cd xcb-proto-1.11
patch -p1 <../xcb-proto_1.11-1.diff
./configure
make
sudo make install
~~~
Note that it will not be installed via `apt` and thus to uninstall you'll need to run `sudo make uninstall` from within the `xcb-proto-1.11` folder.

Now you should be able to compile polybar without problems, just clear the build directory first.


### Fedora build dependencies
~~~ sh
sudo dnf install cmake @development-tools gcc-c++
sudo dnf install cairo-devel xcb-proto xcb-util-devel xcb-util-wm-devel xcb-util-image-devel xcb-util-cursor-devel 

# Optional module dependencies #
################################

# i3
sudo dnf install i3-ipc jsoncpp-devel

# Volume
sudo dnf install alsa-lib-devel

# Pulseaudio
sudo dnf install pulseaudio-libs-devel

# Network
sudo dnf install wireless-tools-devel

# MPD
sudo dnf install libmpdclient-devel

# Github
sudo dnf install libcurl-devel
~~~

### openSUSE build dependencies
~~~sh
# Required
cmake
gcc-c++
cairo-devel
libxcb-devel
python-devel
xcb-proto-devel
xcb-util-image-devel
xcb-util-wm-devel
xcb-util-xrm-devel
xcb-util-cursor-devel

sudo zypper in cmake gcc-c++ cairo-devel libxcb-devel python-devel xcb-proto-devel xcb-util-image-devel xcb-util-wm-devel xcb-util-xrm-devel xcb-util-cursor-devel
~~~

~~~sh
# Optional module dependencies #
################################

# i3 or i3-gaps
i3-devel or i3-gaps-devel
jsoncpp-devel

# Volume
alsa-devel

# Pulseaudio
libpulse-devel

# Xkeyboard 
libxcb-xkb1

# MPD
libmpdclient-devel

# Github
libcurl-devel

# Network
libiw-devel

sudo zypper in alsa-devel libpulse-devel i3-gaps-devel jsoncpp-devel libmpdclient-devel libcurl-devel libiw-devel libxcb-xkb1
~~~

## Building
~~~ sh
# Make sure to type the `git' command as is to clone all git submodules too
git clone --recursive https://github.com/jaagr/polybar
mkdir polybar/build
cd polybar/build
cmake ..
sudo make install
~~~

If you are trying to compile polybar 3.0.5, you'll need to compile with clang as described below.

**Note:** Compilation of some parts is somewhat broken with `gcc-7.1.1` and above, if you run into any problems when running `make` or `sudo make install`, try to install `clang` and use it as a compiler instead of `gcc`, before opening an issue.

To do that run `cmake` again with the following arguments:
```
cmake -DCMAKE_C_COMPILER="clang" -DCMAKE_CXX_COMPILER="clang++" ..
```

#### Enabling Trace Logging (Debugging)
To do that, you need to append the `DEBUG_LOGGER` option to cmake:

```
cmake -DDEBUG_LOGGER=ON ..
```

### FreeBSD
The building process on FreeBSD functions exactly the same as on linux, however, when using clang, you may have to pass `-DCMAKE_EXE_LINKER_FLAGS="-L/usr/local/lib"` to `cmake`. There is also a [port](https://svnweb.freebsd.org/ports/head/x11/polybar/) available.