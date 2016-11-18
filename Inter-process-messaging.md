Support for inter-process messaging can be enabled by defining the bar parameter `enable-ipc = true`.

## Message types

### Hook message for custom/ipc modules
Format: `hook:module/<module-name>/<hook-id>`

See the [module wiki page](https://github.com/jaagr/lemonbuddy/wiki/Module:-ipc) for more details on how to setup message hooks.

### Action message to simulate mouse action
Format: `action:<message>`

This could be used to control a menu module, for example:
~~~ sh
$ echo action:menu-open-1 >/tmp/lemonbuddy_mqueue.<pid>
$ echo action:menu-close >/tmp/lemonbuddy_mqueue.<pid>
~~~

## Sending messages

Messages are written to the processes unique FIFO created at `/tmp/lemonbuddy_mqueue.<pid>` on startup.

If you only have one bar running, you could use the following command to send messages:
~~~ sh
$ echo message >/tmp/lemonbuddy_mqueue.$(pidof lemonbuddy)
~~~

To write a message to all running instances.
~~~ sh
$ echo message >/tmp/lemonbuddy_mqueue.*
~~~

For setups with multiple bars I'd recommend creating symlinks to each channel after launching the process to make it easier to send messages to a specific instance.
~~~ sh
$ lemonbuddy mybar1 &
$ ln -s /tmp/lemonbuddy_mqueue.$! /tmp/ipc-mybar1
$ lemonbuddy mybar2 &
$ ln -s /tmp/lemonbuddy_mqueue.$! /tmp/ipc-mybar2

$ echo message >/tmp/ipc-mybar2
~~~

By using `xprop` you could send a message to a specific bar by clicking on it:
~~~ sh
$ echo message >/tmp/lemonbuddy_mqueue.$(xprop -f c 32 _NET_WM_PID | cut -d ' ' -f 3)
~~~