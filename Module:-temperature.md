This module shows the information about the current temperature.
### Basic settings
  ~~~ ini
  [module/temperature]
  type = internal/temperature

  ; Seconds to sleep between updates
  ; Default: 1
  interval = 0.5

  ; Thermal zone to use
  ; To list all the zone types, run 
  ; $ for i in /sys/class/thermal/thermal_zone*; do echo "$i: $(<$i/type)"; done
  ; Default: 0
  thermal_zone = 0

  ; Threshold temperature to display warning label
  ; Default: 80
  warn-temperature = 60
  ~~~

### Additional formatting
  ~~~ ini
  ; Available tags:
  ;   <label> (default)
  format = <label>

  ; Available tags:
  ;   <label> (default)
  format-warn = <label>

  ; Available tokens:
  ;   %temperature% (default)
  label = TEMP %temperature%

  ; Available tokens:
  ;   %temperature% (default)
  label-warn = TEMP %temperature%
  label-warn-foreground = #f00
  ~~~
