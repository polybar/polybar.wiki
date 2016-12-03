## Where to start

To get started, copy the sample configuration:

~~~ sh
$ install -Dm644 /usr/share/examples/polybar/config $HOME/.config/polybar
$ polybar example
~~~

[![](https://u.teknik.io/x32YI.png)](https://u.teknik.io/x32YI.png)

**NOTE**: You need to manually add the mpd module to `module-{left,center,right}` if you want to use it. It was removed from the default list because the lack of space on smaller monitors.

See the [Configuration wiki page](https://github.com/jaagr/polybar/wiki/Configuration) for more details on how to configure the bar.


## Running the app
~~~
Usage: polybar bar_name [OPTION...]

  -h, --help              Show help options
  -v, --version           Print version information
  -l, --log=LEVEL         Set the logging verbosity (default: WARNING)
                          LEVEL is one of: warning, info, trace
  -q, --quiet             Be quiet (will override -l)
  -c, --config=FILE       Path to the configuration file
  -r, --reload            Reload when the configuration has been modified
  -d, --dump=PARAM        Show value of PARAM in section [bar_name]
  -w, --print-wmname      Print the generated WM_NAME
  -s, --stdout            Output data to stdout instead of drawing the X window
~~~

**NOTE**: It's recommended to only use the `--reload` flag while setting up the bar.


## Launching the bar in your wm's bootstrap routine

Create an executable file containing the startup logic, for example `$HOME/.config/polybar/launch.sh`:
~~~ sh
#!/usr/bin/env sh

# Terminate already running bar instances
killall -q polybar

# Wait until the processes have been shut down
while pgrep -x polybar >/dev/null; do sleep 1; done

# Launch bar1 and bar2
polybar bar1 &
polybar bar2 &

echo "Bars launched..."
~~~

Make it executable:
~~~ sh
$ chmod +x $HOME/.config/polybar/launch.sh
~~~

If you are using **bspwm**, add the following line to `bspwmrc`:
~~~ sh
$HOME/.config/polybar/launch.sh
~~~

If you are using **i3**, add the following line to your configuration:
~~~ sh
exec_always --no-startup-id $HOME/.config/polybar/launch.sh
~~~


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
