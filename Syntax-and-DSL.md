> TODO: Better describe each drawtype.

The configuration syntax is based on the `ini` file format.

  ~~~ ini
  [section/name]
  str = My string
  ; Hint: Quote the value to keep the spaces
  str = "   My string"
  bool = true
  bool = on
  int = 10
  float = 10.0

  ; Values for a defined bar can be referenced using:
  key = ${bar/top.foreground}

  ; Values for the current bar can be referenced using:
  key = ${BAR.foreground}

  ; Other values can be referenced using:
  key = ${section.key}

  ; Environment variables can be referenced using:
  key = ${env:VAR_NAME}
  ~~~
  ~~~ ini
  [section/name]
  ; Most modules define a format-N field
  ; For example, the mpd module defines the following formats:
  ;   format-online = ...
  ;   format-offline = ...
  ;
  ; Each format exposes the following fields:
  ;   format[-NAME]-padding = N (unit: whitespaces)
  ;   format[-NAME]-margin  = N (unit: whitespaces)
  ; (See "Bar settings" for more details on "spacing")
  ;   format[-NAME]-spacing = N (unit: whitespaces)
  ; (This value will displace the format block horizontally by +/-N pixels)
  ;   format[-NAME]-offset  = N (unit: pixels)
  ;   format[-NAME]-foreground = #aa[rrggbb]
  ;   format[-NAME]-background = #aa[rrggbb]
  ;   format[-NAME]-underline  = #aa[rrggbb]
  ;   ^
  ;   |  the underline and overline color is always the same
  ;   v
  ;   format[-NAME]-overline   = #aa[rrggbb]
  ;
  ; The rest of the drawtypes follow the same pattern.
  ;
  ;   label-NAME[-(foreground|background|(under|over)line|font|padding|maxlen|ellipsis)] = ?
  ;   icon-NAME[-(foreground|background|(under|over)line|font|padding)] = ?
  ;   ramp-NAME-[0-9]+[-(foreground|background|(under|over)line|font|padding)] = ?
  ;   animation-NAME-[0-9]+[-(foreground|background|(under|over)line|font|padding)] = ?
  ;
  ;   bar-NAME-width = N (unit: characters)
  ;   bar-NAME-format = (tokens: %fill% %indicator% %empty%)
  ;   bar-NAME-foreground-[0-9]+ = #aarrggbb
  ;   bar-NAME-indicator[-(foreground|background|(under|over)line|font|padding)] =
  ;   bar-NAME-fill[-(foreground|background|(under|over)line|font|padding)] =
  ;   bar-NAME-empty[-(foreground|background|(under|over)line|font|padding)] =
  ;
  ; Example:
  ;
  format-online = <icon-stop> <toggle>   <icon-repeat> <icon-random>   <bar-progress> <label-song>

  format-offline = <label-offline>
  format-offline-offset = -8

  ; Cap the song label without trailing ellipsis
  label-song-maxlen = 30
  label-song-ellipsis = false

  ; By only specifying alpha value, it will be applied to the bar's default foreground
  label-time-foreground = #66

  label-offline =  mpd is off
  label-offline-foreground = #66

  icon-play = 
  icon-pause = 
  icon-stop = 

  bar-progress-width = 30
  bar-progress-indicator = |
  bar-progress-fill = █
  bar-progress-empty = █
  bar-progress-empty-foreground = #44
  ~~~