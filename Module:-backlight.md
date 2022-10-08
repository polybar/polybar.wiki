This module shows information about the current monitor brightness setting.

The values for that are read from files in the `/sys/class/backlight/` folder.
Every folder in `/sys/class/backlight/` represents one backlight in your system
(many desktops will have no backlights at all) and in that subfolder, the
module will use the files `brightness`, `actual_brightness`, and
`max_brightness` to determine the current brightness.

Depending on your device, you may have better results using either the
`brightness` or `actual_brightness` file over the other.
It may even be the case that one of the two never holds the correct values.
This can be controlled using the `use-actual-brightness` setting.

### Basic settings
```ini
[module/backlight]
type = internal/backlight

; Use the following command to list available cards:
; $ ls -1 /sys/class/backlight/
card = intel_backlight

; Use the `/sys/class/backlight/.../actual-brightness` file
; rather than the regular `brightness` file.
; Defaults to true unless the specified card is an amdgpu backlight.
; New in version 3.6.0
use-actual-brightness = true

; Enable changing the backlight with the scroll wheel
; NOTE: This may require additional configuration on some systems. Polybar will
; write to `/sys/class/backlight/${self.card}/brightness` which requires polybar
; to have write access to that file.
; DO NOT RUN POLYBAR AS ROOT. 
; The recommended way is to add the user to the
; `video` group and give that group write-privileges for the `brightness` file.
; See the ArchWiki for more information:
; https://wiki.archlinux.org/index.php/Backlight#ACPI
; Default: false
enable-scroll = true
```

### Additional formatting
```ini
; Available tags:
;   <label> (default)
;   <ramp>
;   <bar>
format = <label>

; Available tokens:
;   %percentage% (default)
label = %percentage%%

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
```

### References

* [Kernel Documentation for `/sys/class/backlight/`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/ABI/stable/sysfs-class-backlight)
