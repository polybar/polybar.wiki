This module shows information about bspwm workspaces. See the [Configuration wiki page](https://github.com/jaagr/lemonbuddy/wiki/Configuration/_edit#global-wm-settings) for details on how to configure the _NET_WM_STRUT_PARTIAL values.

### Basic settings
To override the default path to the bspwm socket file, define the environment variable `BSPWM_SOCKET`.

  ~~~ ini
  [module/bspwm]
  type = internal/bspwm

  ; Only show workspaces defined on the same output as the bar
  ; Default: true
  pin-workspaces = true

  ; Create click handler used to focus workspace
  ; Default: true
  enable-click = false

  ; Create scroll handlers used to cycle workspaces
  ; Default: true
  enable-scroll = false
  ~~~

### Additional formatting
  ~~~ ini
  ; ws-icon-[0-9]+ = label;icon
  ; Note that the label needs to correspond with the bspwm workspace name
  ws-icon-0 = code;♚
  ws-icon-1 = office;♛
  ws-icon-2 = graphics;♜
  ws-icon-3 = mail;♝
  ws-icon-4 = web;♞
  ws-icon-default = ♟

  ; Available tags:
  ;   <label-monitor>
  ;   <label-state> - gets replaced with <label-(active|urgent|occupied|empty)>
  ;   <label-mode> - gets replaced with <label-(monocle|tiled|fullscreen|floating|locked|sticky|private)>
  ; Default: <label-state>
  format = <label-state> <label-mode>

  ; Available tokens:
  ;   %name%
  ; Default: %name%
  label-monitor = %name%

  ; If any values for label-dimmed-N are defined, the workspace/mode
  ; colors will get overridden with those values if the monitor is out of focus
  ; To only override workspaces in a specific state, use:
  ;   label-dimmed-active
  ;   label-dimmed-occupied
  ;   label-dimmed-urgent
  ;   label-dimmed-empty
  label-dimmed-foreground = #555
  label-dimmed-underline = ${bar/top.background}
  label-dimmed-active-background = #f00

  ; Available tokens:
  ;   %name%
  ;   %icon%
  ;   %index%
  ; Default: %icon%  %name%
  label-active = %icon%
  label-active-foreground = #ffffff
  label-active-background = #3f3f3f
  label-active-underline = #fba922

  ; Available tokens:
  ;   %name%
  ;   %icon%
  ;   %index%
  ; Default: %icon%  %name%
  label-occupied = %icon%
  label-occupied-underline = #555555

  ; Available tokens:
  ;   %name%
  ;   %icon%
  ;   %index%
  ; Default: %icon%  %name%
  label-urgent = %icon%
  label-urgent-foreground = #000000
  label-urgent-background = #bd2c40
  label-urgent-underline = #9b0a20

  ; Available tokens:
  ;   %name%
  ;   %icon%
  ;   %index%
  ; Default: %icon%  %name%
  label-empty = %icon%
  label-empty-foreground = #55

  ; The following labels will be used to indicate the layout/mode
  ; for the focused workspace. Requires <label-mode>
  ;
  ; Available tokens:
  ;   None
  ;label-monocle = 
  ;label-tiled = 
  ;label-fullscreen = 
  ;label-floating = 
  ;label-locked = 
  ;label-locked-foreground = #bd2c40
  ;label-sticky = 
  ;label-sticky-foreground = #fba922
  ;label-private = 
  ;label-private-foreground = #bd2c40
  ~~~