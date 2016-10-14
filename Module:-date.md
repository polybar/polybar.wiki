This module shows information about the current date.

### Basic settings
  ~~~ ini
  [module/date]
  type = internal/date

  ; Seconds to sleep between updates
  ;interval = 1.0

  ; see "man date" for details on how to format the date string
  ; NOTE: if you want to use syntax tags here you need to use %%{...}
  date = %Y-%m-%d% %H:%M

  ; if `date-alt` is defined, clicking the area will toggle between formats
  date-alt = %%{F#fba922}%A%%{F#ff}, %d %B %Y  %H:%M:%S
  ~~~

### Additional formatting
  ~~~ ini
  ; Available tags:
  ;   <date> (default)
  format = 🕓 <date>
  format-background = #55ff3399
  format-foreground = #fff
  ~~~
