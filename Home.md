## Where to start

To get started, copy the sample configuration:

~~~ sh
$ install -Dm644 /usr/local/share/doc/polybar/config $HOME/.config/polybar/config
$ polybar example
~~~

This sample configuration may not be fully functional on your machine without modifications. It is meant to be a starting point and to showcase the different configuration options.

**Note:** The sample configuration may be also located at `/usr/share/doc/polybar/config` depending on how you installed polybar.

[![](https://u.teknik.io/x32YI.png)](https://u.teknik.io/x32YI.png)

See the [Configuration wiki page](https://github.com/polybar/polybar/wiki/Configuration) for more details on how to configure the bar.


## Running the app
~~~
Usage: polybar [OPTION]... BAR

  -h, --help               Display this help and exit
  -v, --version            Display build details and exit
  -l, --log=LEVEL          Set the logging verbosity (default: WARNING)
                           LEVEL is one of: error, warning, info, trace
  -q, --quiet              Be quiet (will override -l)
  -c, --config=FILE        Path to the configuration file
  -r, --reload             Reload when the configuration has been modified
  -d, --dump=PARAM         Print value of PARAM in bar section and exit
  -m, --list-monitors      Print list of available monitors and exit
  -w, --print-wmname       Print the generated WM_NAME and exit
  -s, --stdout             Output data to stdout instead of drawing it to the X window
  -p, --png=FILE           Save png snapshot to FILE after running for 3 seconds
~~~


## Launching the bar in your wm's bootstrap routine

Create an executable file containing the startup logic, for example `$HOME/.config/polybar/launch.sh`:
~~~ sh
#!/usr/bin/env bash

# Terminate already running bar instances
killall -q polybar
# If all your bars have ipc enabled, you can also use 
# polybar-msg cmd quit

# Launch bar1 and bar2
echo "---" | tee -a /tmp/polybar1.log /tmp/polybar2.log
polybar bar1 >>/tmp/polybar1.log 2>&1 &
polybar bar2 >>/tmp/polybar2.log 2>&1 &

echo "Bars launched..."
~~~

Make sure you use the name(s) of the bar(s) from your config.

Make it executable:
~~~ sh
$ chmod +x $HOME/.config/polybar/launch.sh
~~~

If you are using **bspwm**, add the following line to `bspwmrc`:
~~~ sh
$HOME/.config/polybar/launch.sh
~~~

If you are using **i3**, add the following lines to your configuration:
~~~ sh
exec_always --no-startup-id $HOME/.config/polybar/launch.sh
~~~

and remove these
~~~ sh
bar {
    i3bar_command i3bar
}
~~~
The first line executes the startup script; the second disables i3's default bar 

## Override monitor

By defining a reference to an environment variable you could override the monitor at launch:
~~~ dosini
[bar/mybar]
monitor = ${env:MONITOR:fallback-value}
....
~~~
~~~ sh
$ MONITOR=override-value polybar mybar
~~~

### Dealing with XRandR 1.5+ randomized monitor names
If your polybar configuration uses the `monitor` configuration variable and sometimes fails to start because XRandR 1.5+ is creating randomized monitor names, you can fix this by specifying the `MONITOR` environment variable as shown above, and setting it in your launch.sh script like this:

~~~ sh
MONITOR=$(polybar -m|tail -1|sed -e 's/:.*$//g')
~~~

## i3: Make the bar appear below windows

To allow other windows to be placed above the bar, or to avoid having the bar visible when in fullscreen mode, you need to use the following two parameters. Note that it will tell the window manager to back off so no area will be reserved, etc.

~~~ dosini
[bar/mybar]
override-redirect = true
wm-restack = i3
~~~
