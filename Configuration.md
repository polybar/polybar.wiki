## Syntax and DSL
The configuration uses the [INI file format](https://en.wikipedia.org/wiki/INI_file).

~~~ ini
[section/name]
str = My string
bool = true
bool = on
int = 10
float = 10.0

; Quote string values if you want to keep surrounding spaces
str = "   My string"

; Lists are defined using a 0-based index
mylist-0 = value
mylist-1 = value
mylist-2 = value
~~~

## Referencing values
~~~ ini
; You can reference a value in another section using:
key = ${section.key}

; Values in the same section can be referenced using:
key = ${self.key}

; Values for a defined bar can be referenced using:
key = ${bar/top.foreground}

; Values for the current bar can be referenced using:
key = ${root.foreground}

; Environment variables can be referenced using:
key = ${env:VAR:fallback value}

; Values in the X resources db can be referenced using:
key = ${xrdb:KEY:fallback value}
~~~

## Custom variables
~~~ ini
; You can create your own local variables, for example:

[colors]
black = #000
white = #fff
blue = #00f
green = #0f0

[modules/tmp]
format-background = ${colors.black}
format-foreground = ${colors.white}
~~~

## Bar settings
~~~ ini
[bar/mybar]
; Use the following command to list available outputs:
; If unspecified, the application will pick the first one it finds.
; $ xrandr -q | grep " connected" | cut -d ' ' -f1
monitor = HDMI1

; Put the bar at the bottom of the screen
; Default: false
bottom = true

; Dimensions defined as pixel value or percentage
width = 100%
height = 30

; Offset defined as pixel value or percentage
; Default: 0
offset-x = 10%
offset-y = 25

; Background color
; Default: #fff
background = #ee2255ff

; Foreground color
; Default: #000
foreground = #eefafafa

; @deprecated: Use `{underline,overline}-color` instead
linecolor = #f00
; @deprecated: Use `{underline,overline}-size` instead
lineheight = 1

; Under- and overline values
; Default: 1
underline-size = 2
; Default: #f00
underline-color = #00f
; Default: 1
overline-size = 2
; Default: #f00
overline-color = #0f0

; Size applied to all borders
; Default: 0
border-size = 2
; Color applied to all borders
border-color = #ff9900
; Per border values can be specified using:
;   border-top
;   border-top-color
;   border-bottom
;   border-bottom-color
;   border-left
;   border-left-color
;   border-right
;   border-right-color

; Number of spaces to add at the beginning/end of the bar
; Default: 0
padding-left = 5
padding-right = 2

; Number of spaces to add before/after each module
; Default: 0
module-margin-left = 3
; Default: 2
module-margin-right = 3

; Fonts are defined using <font-name>;<vertical-offset>
; Font names can be specified using a fontconfig matching rule or a XLFD string.
; The offset value sets the fonts vertical offset (negative value to pull up).
; See the Fonts wiki page for more details
font-0 = NotoSans-Regular:size=8;0
font-1 = MaterialIcons:size=10;0
font-2 = Termsynu:size=8;-1
font-3 = FontAwesome:size=10;0

; Define what modules to output
modules-left = cpu ram
modules-center = label
modules-right = clock

; The separator will be inserted between the output of each module
; Default: none
separator = |

; Force docking mode
; It is recommended to use the default value (false) if you are
; using a WM that supports the EWMH atom _NET_WM_STRUT_PARTIAL
; Default: false
dock = true

; This value is used as a multiplier when adding spaces between elements
; Default: 0
spacing = 3

; Value to be used to set the WM_NAME atom
; Default: polybar-[BAR]_[MONITOR]
wm-name = mybar

; Locale used to localize module output (for example date)
; Default: none
locale = sv_SE.UTF-8

; Position of the tray container
; If undefined, tray support will be disabled
; NOTE: A center aligned tray will cover center aligned modules.
;
; Available positions:
;   left
;   center
;   right
tray-position = right

; If true, the bar will not shift its
; contents when the tray changes
tray-detached = false

; Tray icon max size
tray-maxsize = 16

; Enable pseudo transparency
; Will automatically be enabled if a fully transparent
; background color is defined using `tray-background`
; Default: false
tray-transparent = true

; Background color for the tray container
; By default the tray container will use the bar
; background color.
; Note: 32 bit alpha blending is not supported.
tray-background = #dd423885

; Offset defined as pixel value or percentage
tray-offset-x = 0
tray-offset-y = 0

; Pad the sides of each tray icon
tray-padding = 4

; Scale factor for tray clients
tray-scale = 1.0

; Restack the bar window and put it above the
; selected window manager's root
;
; Fixes the issue where the bar is being drawn
; on top of fullscreen window's
;
; Currently supported WM's:
;   bspwm
;   i3 (when using: dock = true)
; Default: none
wm-restack = bspwm

; Enable support for inter-process messaging
; See the Messaging wiki page for more details.
; Default: false
enable-ipc = true
~~~


## Global WM settings
~~~ ini
[global/wm]
; Adjust the _NET_WM_STRUT_PARTIAL top value
;   Used for top aligned bars
margin-bottom = 8

; Adjust the _NET_WM_STRUT_PARTIAL bottom value
;   Used for bottom aligned bars
margin-top = -4
~~~

## Application settings
~~~ ini
[settings]
; The throttle settings lets the eventloop swallow up til X events
; if they happen within Y millisecond after first event was received.
; This is done to prevent flood of update event.
;
; For example if 5 modules emit an update event at the same time, we really
; just care about the last one. But if we wait too long for events to swallow
; the bar would appear sluggish so we continue if timeout
; expires or limit is reached.
;
; Default values:
throttle-ms = 10
throttle-limit = 5
~~~