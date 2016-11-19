This module show the title of the currently focused window.

**NOTE**: Requires a WM that supports the EWMH atom _NET_ACTIVE_DESKTOP.

### Basic settings
  ~~~ ini
  [module/title]
  type = internal/xwindow
  ~~~

### Additional formatting
  ~~~ ini
  ; Available tags:
  ;   <label> (default)
  format-background = #f00
  format-foreground = #000
  format-padding = 4

  ; Available tokens:
  ;   %title%
  ; Default: %title%
  label = Window: %title%
  label-maxlen = 50
  ~~~