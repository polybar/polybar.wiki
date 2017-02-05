# Contents
- [Archlinux updates](#archlinux-updates)
- [OpenVPN](#openvpn)
- [Per-core Temparatures](#per-core-temperatures)
- [Unread mail (IMAP)](#unread-mail-imap)
- [Weather](#weather)
- [Redshift](#redshift)

----------------------------------------

# Archlinux updates

![pkg](http://ptpb.pw/IgGS.png)

## Dependencies

* [aur: cower](https://aur.archlinux.org/packages/cower/)
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create ``.config/polybar/pkg.sh`` script
```
#!/bin/bash
pac=$(checkupdates | wc -l)
aur=$(cower -u | wc -l)

check=$((pac + aur))
if [[ "$check" != "0" ]]
then
    echo "$pac %{F#5b5b5b}%{F-} $aur"
fi
```

* Add awesome font in polybar
```
font-3 = FontAwesome:pixelsize=14;0
```

## Module

```
[module/pkg]
type = custom/script
interval = 1200
format = <label>
format-underline = #dc322f
label = "%output:0:30%"
exec = .config/polybar/pkg.sh
exec-if = "ping -q -w 2 -c 1 176.34.135.167 > /dev/null"
```

## How it works

1 check with duckduckgo.com if you're connected to internet  
2 check if there are updates  
3 if yes, it prints left side : pacman updates, right side : aur updates  

----------------------------------------

# openVPN

![vpn](http://ptpb.pw/GktG.png)

## Dependencies

* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup

* Add awesome font in polybar
```
font-3 = FontAwesome:pixelsize=14;0
```

## Module

```
[module/vpncheck]
type = custom/script
exec = pgrep openvpn
interval = 5
label = vpn
format-underline = #268bd2
format-prefix = " "
format-prefix-foreground = #5b
```

----------------------------------------

# Per-core Temperatures

![core-temps](http://i.imgur.com/0Gfq4o5.png)

## Dependencies

* [lm_sensors](https://archlinux.org/packages/lm_sensors)
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup

* [Configure lm_sensors](https://wiki.archlinux.org/index.php/lm_sensors)

* Add awesome font in polybar
```
font-3 = FontAwesome:pixelsize=14;0
```

## Module

```
[module/coretemps]
type = custom/script
exec-if = sensors
exec = sensors | grep Core | awk '{print substr($3, 2, length($3)-5)}' | tr '\n' ' ' | sed 's/ /°C  /g' | sed 's/  $//'
format-prefix = " "
format-prefix-foreground = ${colors.foreground-alt}
```

----------------------------------------

# Unread mail (IMAP)
![mail](http://i.imgur.com/NOOU5hG.png)

## Dependencies

* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create ``.config/polybar/mail`` script
```
#!/usr/bin/python

import imaplib
obj = imaplib.IMAP4_SSL('imap.gmail.com',993)
obj.login('email','pass') # write your email and password
obj.select()
print(len(obj.search(None, 'UnSeen')[1][0].split()))
```

* Add awesome font in polybar
```
font-3 = FontAwesome:pixelsize=14;0
```

## Module

```
[module/mail]
type = custom/script
interval = 10
format = <label>
format-prefix = "  "
format-prefix-foreground = ${colors.foreground-alt}
exec = ~/.config/polybar/mail
```

## Attention
For Gmail, you must allow less secure apps (https://myaccount.google.com/security#connectedapps)

----------------------------------------

# Weather
![weather](http://i.imgur.com/RsIIphP.png)

## Dependencies

* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* An OpenWeatherMap API key [available here](https://openweathermap.org/appid).

## Setup
* Create ``.config/polybar/weather`` script
```
#!/bin/python

import urllib.request, json

city = "Kiev"
api_key = "your api key" 

weather = eval(str(urllib.request.urlopen("http://api.openweathermap.org/data/2.5/weather?q={}&APPID={}".format(city, api_key)).read())[2:-1])

info = weather["weather"][0]["description"].capitalize()
temp = int(float(weather["main"]["temp"]) - 272.15)

print("%s, %i °C" % (info, temp))
```

* Add awesome font in polybar
```
font-3 = FontAwesome:pixelsize=14;0
```

## Module

```
[module/weather]
type = custom/script
interval = 10
format = <label>
format-prefix = " "
format-prefix-foreground = ${colors.foreground-alt}
exec = ~/.config/polybar/weather
```

----------------------------------------