~~~
Usage: lemonbuddy bar_name [OPTION...]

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

Create an executable file containing the startup logic, for example `$HOME/.config/lemonbuddy/launch.sh`:
  ~~~ sh
  #!/usr/bin/env sh

  # Terminate already running bar instances
  killall -q lemonbuddy

  # Wait until the processes have been shut down
  while pgrep -x lemonbuddy >/dev/null; do sleep 1; done

  # Launch bar1 and bar2
  lemonbuddy bar1 &
  lemonbuddy bar2 &

  echo "Bars launched..."
  ~~~

Make it executable:
  ~~~ sh
  $ chmod +x $HOME/.config/lemonbuddy/launch.sh
  ~~~

If you are using **bspwm**, add the following line to `bspwmrc`:
  ~~~ sh
  $HOME/.config/lemonbuddy/launch.sh
  ~~~

If you are using **i3**, add the following line to your configuration:
  ~~~ sh
  exec_always --no-startup-id $HOME/.config/lemonbuddy/launch.sh
  ~~~


## Override monitor

By defining a reference to an environment variable you could override the monitor at launch:
  ~~~ dosini
  [bar/mybar]
  monitor = ${env:MONITOR:fallback-value}
  ....
  ~~~
  ~~~ sh
  $ MONITOR=override-value lemonbuddy mybar
  ~~~