## Dependencies
See the [README](/jaagr/polybar/#dependencies) for a general list of dependencies.

Click [here](/jaagr/polybar#getting-started) to check if polybar was already packaged for your distro.

### Build Dependencies
The following dependencies are only needed during compilation, you can remove them, if you don't need them, after you built polybar

| Build Dependency | apt-get | Fedora | openSUSE |
| ---------- | ------- | ------ | -------- |
| gcc >= 5.1 | `build-essential` | `gcc-c++` | `gcc` |
| clang >= 3.4 | `clang-5.0` or <br /> `clang-6.0` or <br /> `clang-7.0` | `clang` | `clang` |
| git | `git` | `git` | `git` |
| cmake >= 3.1| `cmake`  <br />`cmake-data`  <br />`pkg-config` | `cmake` <br />`@development-tools` | `cmake` |

**Note:** You only need either `gcc` or `clang`.

### Dependencies
These are the hard dependencies, you cannot build or run polybar without them:

| Dependency | apt-get | Fedora | openSUSE |
| ---------- | ------- | ------ | -------- |
| cairo | `libcairo2-dev` | `cairo-devel` | `cairo-devel` |
| libxcb | `libxcb1-dev` <br />`libxcb-util0-dev` <br />`libxcb-randr0-dev` <br />`libxcb-composite0-dev` | `xcb-util-devel` <br />`libxcb-devel` | `libxcb-devel` |
| xcb-proto | `python-xcbgen`  <br />`xcb-proto` | `xcb-proto` | `python-devel` <br />`xcb-proto-devel` |
| xcb-util-image | `libxcb-image0-dev` | `xcb-util-image-devel` | `xcb-util-image-devel` |
| xcb-util-wm | `libxcb-ewmh-dev` <br />`libxcb-icccm4-dev` | `xcb-util-wm-devel` | `xcb-util-wm-devel` |

All above dependencies paste-friendly for apt:
```bash
apt install build-essential git cmake cmake-data pkg-config libcairo2-dev libxcb1-dev libxcb-util0-dev libxcb-randr0-dev libxcb-composite0-dev python-xcbgen xcb-proto libxcb-image0-dev libxcb-ewmh-dev libxcb-icccm4-dev
```

### Optional Dependencies

These dependencies enable optional features in polybar, if they are installed during compilation:

| Optional Dependency | Required for | apt-get | Fedora | openSUSE |
| --------------------- | ------------ | ------- | ------ | -------- |
| xcb-xkb | `internal/xkeyboard` | `libxcb-xkb-dev` | - | `libxcb-xkb1` |
| xbc-util-xrm | `${xrdb:...}` | `libxcb-xrm-dev` | `libxcb-xrm-devel` | `xcb-util-xrm-devel` |
| xcb-util-cursor | `cursor-click` <br />`cursor-scroll` | `libxcb-cursor-dev` | `xcb-util-cursor-devel` | `xcb-util-cursor-devel` |
| alsa-lib | `internal/alsa` | `libasound2-dev` | `alsa-lib-devel` | `alsa-devel` |
| libpulse | `internal/pulseaudio` | `libpulse-dev` | `pulseaudio-libs-devel` | `libpulse-devel` |
| i3-wm | `internal/i3` | `i3-wm`  | `i3-ipc` | `i3-devel` or <br />`i3-gaps-devel` |
| jsoncpp | `internal/i3` | `libjsoncpp-dev` | `jsoncpp-devel` | `jsoncpp-devel` |
| libmpdclient | `internal/mpd` | `libmpdclient-dev` | `libmpdclient-devel` | `libmpdclient-devel` |
| libcurl | `internal/github` | `libcurl4-openssl-dev` <br /> (or `libcurlpp-dev`) | `libcurl-devel` | `libcurl-devel` |
| wireless_tools (deprecated) | `internal/network` | `libiw-dev` | `wireless-tools-devel` | `wireless-tools` <br />`libiw-devel` |
| libnl-genl | `internal/network` | `libnl-genl-3-dev` | `libnl3-devel` | `libnl3-devel` |

**Note:** If you have enabled any optional feature during installation, the dependencies for that feature need to remain installed, otherwise polybar may not start.

## Building
~~~ sh
# Make sure to type the `git' command as is to clone all git submodules too
git clone --recursive https://github.com/jaagr/polybar
mkdir polybar/build
cd polybar/build
cmake ..
sudo make install
~~~

Before opening an issue about a failed build, please first try to [compile with clang](#building-with-clang) to make sure it fails with both gcc and clang.

### Building with clang
In some circumstances the compilation might fail when using gcc and you will have to use clang to compile polybar. 

To do that, in the `cmake ..` step above, run the following command instead:
```
cmake -DCMAKE_C_COMPILER="clang" -DCMAKE_CXX_COMPILER="clang++" ..
```

### Enabling Trace Logging (Debugging)
**Note:** In versions newer than 3.1.0 trace logging is enabled by default.

To enable trace logging (allowing you to run polybar with `-l trace`), you need to append the `DEBUG_LOGGER` option to cmake:
```
cmake -DDEBUG_LOGGER=ON ..
```

### FreeBSD
The building process on FreeBSD functions exactly the same as on linux, however, when using clang, you may have to pass `-DCMAKE_EXE_LINKER_FLAGS="-L/usr/local/lib"` to `cmake`. There is also a [port](https://svnweb.freebsd.org/ports/head/x11/polybar/) available.

## Uninstalling
If you have installed polybar using a package manager, the package manager will provide the uninstall feature.

If you have manually compiled and installed polybar, go into the `build` folder where you originally ran `make install`. There you can run `sudo make uninstall` to remove all installed files from your system.

**Warning:** `make uninstall` will try to delete all files listed in the `install_manifest.txt` file inside your `build` folder. Make sure you first check that it won't delete any important files.
