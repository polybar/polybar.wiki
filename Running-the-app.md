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
