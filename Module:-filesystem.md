This module shows information about mounted filesystems.

**NOTE:** The module is currently limited to mountpoints.

### Basic settings

  ~~~ ini
  [module/filesystem]
  type = internal/fs

  ; Mountpoints to display
  mount-0 = /
  mount-1 = /home
  mount-2 = /var

  ; Seconds to sleep between updates
  ; Default: 30
  interval = 10

  ; Display fixed precision values 
  ; Default: false
  fixed-values = true

  ; Spacing between entries
  ; Default: 2
  spacing = 4
  
  bar-used-width = 10
  bar-used-foreground-0 = #55aa55
  bar-used-foreground-1 = #55aa55
  bar-used-foreground-2 = #f5a70a
  bar-used-foreground-3 = #ff5555
  bar-used-gradient = false
  bar-used-indicator = │
  bar-used-indicator-font = 2
  bar-used-indicator-foreground = #ff
  bar-used-fill = ─
  bar-used-fill-font = 2
  bar-used-empty = ─
  bar-used-empty-font = 2
  bar-used-empty-foreground = #55
  ~~~

### Additional formatting
  ~~~ ini
  ; Available tags:
  ;   <label-mounted> (default)
  ;   <bar-free>
  ;   <bar-used>
  ;   <ramp-capacity>
  format-mounted = <label-mounted> <bar-used>

  ; Available tags:
  ;   <label-unmounted> (default)
  format-unmounted = <label-mounted>

  ; Available tokens:
  ;   %mountpoint%
  ;   %type%
  ;   %fsname%
  ;   %percentage_free%
  ;   %percentage_used%
  ;   %total%
  ;   %free%
  ;   %used%
  label-mounted = %mountpoint%: %percentage_free% of %total%

  ; Available tokens:
  ;   %mountpoint%
  label-unmounted = %mountpoint%: not mounted
  label-unmounted-foreground = #55
  ~~~