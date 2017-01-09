This module lets you define hooks to be triggered when a matching ipc message is received. The hook will execute its defined shell command and the output from it will be printed as the module content.

The name of the defined hooks will be the module name plus the hooks 1-based index number, for example: `module/ipc1`. The resulting payload to be used when sending an ipc message would be `hook:module/ipc1`, for example:

~~~ sh
$ echo hook:module/ipc1 >>/tmp/polybar_mqueue.*
~~~

**NOTE:** Requires messaging support to be enabled for the parent bar: `enable-ipc = true`

### Basic settings

~~~ ini
[module/subscriber]
type = internal/ipc

; Define the command to be executed
; when the hook is triggered
hook-0 = date
hook-1 = whoami
hook-2 = echo "Files in ${HOME}: $(ls -1a ~ | wc -l)"

; Hook to execute on launch. The index is 1-based and using
; the example below (2) `whoami` would be executed on launch.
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
click-left = echo left
click-middle = echo middle
click-right = echo right
scroll-up = echo scroll up
scroll-down = echo scroll down
~~~