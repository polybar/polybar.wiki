**If this module doesn't work for you, try to use [the new xbacklight module](https://github.com/jaagr/polybar/wiki/Module:-xbacklight)**
**Note:** New module/xbacklight doesn't work with intel_backlight ==^ so just carry on with module/backlight. Check out how to add the scroll action with "light" application in the commented format section below.

---

This module shows information about the current monitor backlight setting.

### Basic settings
~~~ ini
[module/backlight]
type = internal/backlight

; Use the following command to list available cards:
; $ ls -1 /sys/class/backlight/
card = intel_backlight
~~~

### Additional formatting
~~~ ini
; Available tags:
;   <label> (default)
;   <ramp>
;   <bar>
; Add scroll ability with actions & light application:
;   %{A4:light -A 1: A5:light -U 1:} <ramp><label> %{A A}
format = <label>

; Available tokens:
;   %percentage% (default)
label = %percentage%%

; Only applies if <ramp> is used
ramp-0 = 🌕
ramp-1 = 🌔
ramp-2 = 🌓
ramp-3 = 🌒
ramp-4 = 🌑

; Only applies if <bar> is used
bar-width = 10
bar-indicator = |
bar-fill = ─
bar-empty = ─
~~~
