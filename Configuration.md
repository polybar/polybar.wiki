### Application settings
  ~~~ ini                                                                                                                       
  [settings]                                                                                                                    
  ; Limit the amount of update events within a set timeframe:                                                                   
  ; - "Allow <throttle-limit> updates within <throttle-ms> of time"                                                             
  ; Default values:                                                                                                             
  throttle-limit = 3                                                                                                            
  throttle-ms = 60                                                                                                              
  ~~~ 

### Bar settings

The following configuration defines a bar named `mybar`.

  ~~~ ini
  [bar/mybar]
  ; Use the following command to list available outputs:
  ; If unspecified, the application will pick the first one it finds.
  ; $ xrandr -q | grep " connected" | cut -d ' ' -f1
  monitor = HDMI1

  ; Omit the % to specify the width in pixels
  width = 100%
  height = 30

  ; Offset value defined in pixels
  ; Default: 0
  offset-x = 0
  offset-y = 0

  ; Put the bar at the bottom of the screen
  ; Default: false
  bottom = true

  ; Weather to force docking mode or not
  ; If you are using i3wm it's recommended to use the default value
  ; Default: false
  dock = true

  ; This value is used as a multiplier when adding spaces between elements
  ; Default: 0
  spacing = 3

  ; Height of under-/overline
  ; Default: 0
  lineheight = 14

  ; Background color
  ; Default: #ffffffff
  background = #ee222222

  ; Foreground color
  ; Default: #ff000000
  foreground = #eefafafa

  ; Under-/overline color
  ; Default: #ff000000
  linecolor = ${bar/mybar.background}

  ; Borders
  ; Size to be used for all borders
  ; Default: 0
  border-size = 2
  ; Color to be used for all borders
  border-color = #ff9900
  ; Per-border values
  ;border-top = 1
  ;border-top-color = #ff9900
  ;border-bottom = 2
  ;border-bottom-color = #5d00ff
  ;border-left = 3
  ;border-right-color = #ff0059

  ; Number of spaces to add at the beginning/end of the bar
  ; Default: 0
  padding-left = 5
  padding-right = 2

  ; Amount of spaces to add before/after each module
  ; Default: 0
  module-margin-left = 3
  ; Default: 2
  module-margin-right = 3

  ; Fonts are defined using: <FontName>;<Offset>
  font-0 = NotoSans-Regular:size=8;0
  font-1 = MaterialIcons:size=10;0
  font-2 = Termsynu:size=8;-1
  font-3 = FontAwesome:size=10;0

  ; The separator will be inserted between the output of each module
  ; Default: none
  separator = |

  ; Value to be used to set the WM_NAME atom
  ; Default: lemonbuddy-[BAR]_[MONITOR]
  wm-name = mybar

  ; Locale used to localize module output (for example date)
  ; Default: none
  locale = sv_SE.UTF-8

  ; Define what modules to output
  modules-left = cpu ram
  modules-center = label
  modules-right = clock

  ; Position of the tray container
  ; If undefined, tray support will be disabled
  ;
  ; Available positions:
  ;   left
  ;   right
  tray-position = right

  ; Restack the bar window and put it above the
  ; selected window manager's root
  ;
  ; Fixes the issue where the bar is being drawn
  ; on top of fullscreen window's
  ;
  ; Currently supported WM's:
  ;   bspwm
  ;   i3
  ; Default: none
  wm-restack = bspwm
  ~~~