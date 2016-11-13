This module shows information about mounted filesystems.

### Basic settings
  ~~~ ini
  [module/filesystem]
  type = internal/fs

  ; Mountpoints to display
  ; NOTE: disk was a poor choice of words but the
  ; module will support block devices later as well
  disk-0 = /
  disk-1 = /home
  disk-2 = /var

  ; Seconds to sleep between updates
  ; Default: 30
  interval = 10

  ; Display fixed precision values 
  ; Default: false
  fixed-values = true

  ; Spacing between entries
  ; Default: 2
  spacing = 4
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