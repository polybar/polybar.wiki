This module lets you define hooks to be triggered when a matching ipc message is received. The hook will execute its defined shell command and the output from it will be printed as the module content.

The name of the defined hooks will be the module name plus the hooks 1-based index number, for example: `module/ipc1`. The resulting payload to be used when sending an ipc message would be `hook:module/ipc1`, for example:

~~~ sh
$ echo hook:module/ipc1 >>/tmp/polybar_mqueue.*
# or with the available ipc tool
$ polybar-msg [-p pid] hook ipc 1
~~~

**NOTE:** Requires messaging support to be enabled for the parent bar: `enable-ipc = true`

### Basic settings

~~~ ini
[module/subscriber]
type = custom/ipc

; Define the command to be executed when the hook is triggered
; Available tokens:
;   %pid% (id of the parent polybar process)
hook-0 = date
hook-1 = whoami
hook-2 = echo "Files in ${HOME}: $(ls -1a ~ | wc -l)"

; Hook to execute on launch. The index is 1-based and using
; the example below (2) `whoami` would be executed on launch.
; If 0 is specified, no hook is run on launch
; Default: 0
initial = 2
~~~

### Additional formatting
~~~ ini
; Available tags:
;   <output> (default)
format = <output>
format-foreground = #f00
format-background = #fff

; Mouse actions
; Available tokens:
;   %pid% (id of the parent polybar process)
click-left =
click-middle =
click-right =
scroll-up =
scroll-down =
double-click-left =
double-click-right =
~~~

### Examples

Sample module with self-updating click actions:

~~~ dosini
[module/demo]
type = custom/ipc
hook-0 = echo foobar
hook-1 = date +%s
hook-2 = whoami
initial = 1
click-left = polybar-msg -p %pid% hook demo 1
click-right = polybar-msg -p %pid% hook demo 2
double-click-left = polybar-msg -p %pid% hook demo 3
~~~
