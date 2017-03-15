## Dependencies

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
libxcb-xkb-dev
pkg-config
python-xcbgen
xcb-proto

# Enables support for getting values from the X resource db
libxcb-xrm-dev

# Enables the internal i3 module
i3-wm

# Enables the internal volume module
libasound2-dev

# Enables the internal mpd module
libmpdclient-dev

# Enables the internal network module
libiw-dev

# Enables the internal github module
libcurl4-openssl-dev
~~~

~~~ sh
sudo apt install cmake cmake-data libcairo2-dev libxcb1-dev libxcb-ewmh-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-randr0-dev libxcb-util0-dev libxcb-xkb-dev pkg-config python-xcbgen xcb-proto libxcb-xrm-dev i3-wm libasound2-dev libmpdclient-dev libiw-dev libcurl4-openssl-dev
~~~

### Fedora build dependencies
~~~ sh
sudo dnf install cmake @development-tools gcc-c++
sudo dnf install cairo-devel xcb-proto xcb-util-devel xcb-util-wm-devel xcb-util-image-devel 

# Optional module dependencies #
################################

# i3
sudo dnf install i3-ipc jsoncpp-devel

# Volume
sudo dnf install alsa-lib-devel

# Network
sudo dnf install wireless-tools-devel

# MPD
sudo dnf install libmpdclient-devel

# Github
sudo dnf install libcurl-devel
~~~

## Building
~~~ sh
git clone --recursive https://github.com/jaagr/polybar
mkdir polybar/build
cd polybar/build
cmake ..
sudo make install
~~~