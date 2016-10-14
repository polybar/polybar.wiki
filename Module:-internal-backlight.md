This module shows information about the current monitor backlight setting.

## Module configuration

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
  ;format = <label> <ramp>

  ; Available tokens:
  ;   %percentage% (default)
  label = %percentage%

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
