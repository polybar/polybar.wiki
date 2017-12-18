## Attention :)

We have started to maintain a repository for user contributed scripts: [polybar-scripts](https://github.com/x70b1/polybar-scripts)

The scripts on this page will be copied one by one. If you want to help or add a new script, send a pull request.

***


This is a list of modules written by polybar users. They can be added to the bar using a [`custom/script`](https://github.com/jaagr/polybar/wiki/Module:-script) module.

**Disclaimer:** These scripts are not tested by the polybar developers, use them at your own risk.

# Contents
- [Archlinux updates](#archlinux-updates)
- [Dropbox](#dropbox)
- [OpenVPN](#openvpn)
- [Per-core Temperatures](#per-core-temperatures)
- [Gmail](#gmail)
- [Unread mail (IMAP)](#unread-mail-imap)
- [Reddit](#reddit)
- [Chess.com](#chesscom)
- [Weather](#weather)
- [Weather Icons](#weather-icons)
- [Redshift](#redshift)
- [Hamster Time Tracker](#hamster-time-tracker)
- [Music Player - Basic track info (MPRIS)](#music-player---basic-track-info-mpris)
- [Qmmp - info & control](#qmmp---info--control)
- [Pomodoro](#pomodoro-timer)
- [Trash](#trash)
- [Bitcoin](#bitcoin)
- [pulseaudio volume](#pulseaudio-volume)
- [moc - info & control](#moc---info--control)
- [anews](#anews)
- [Compton](#compton)
- [cmus](#cmus)
- [mpv](#mpv)
- [Bluetooth](#bluetooth)
- [Kernel version](#kernel-version)
- [CPU Load](#cpu-load)
- [Battery through TLP](#battery-through-tlp---supporting-de-facto-multiple-batteries)
- [Claudius](#claudius)
- [USB](#usb)
- [Uptime](#uptime)
- [XMonad](#xmonad)
----------------------------------------

# Archlinux updates
![pkg](http://ptpb.pw/IgGS.png)

## Dependencies
* [aur: cower](https://aur.archlinux.org/packages/cower/)
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create `~/.config/polybar/pkg.sh` script
```bash
#!/bin/bash
pac=$(checkupdates 2> /dev/null | wc -l)
aur=$(cower -u 2> /dev/null | wc -l)

echo "$pac %{F#5b5b5b}%{F-} $aur"
```

## Module
```ini
[module/pkg]
type = custom/script
interval = 1200
format = <label>
format-underline = #dc322f
label = "%output:0:30%"
exec = ~/.config/polybar/pkg.sh
```
----------------------------------------

# openVPN
![vpn](http://ptpb.pw/GktG.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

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

## Module
```ini
[module/coretemps]
type = custom/script
exec-if = sensors
exec = sensors | grep Core | awk '{print substr($3, 2, length($3)-5)}' | tr '\n' ' ' | sed 's/ /°C  /g' | sed 's/  $//'
format-prefix = " "
format-prefix-foreground = ${colors.foreground-alt}
```

# Per-core Temperatures - more elaborate colors
![core-temps-second-one](http://i.imgur.com/oDbNKJc.png)
![core-temps-second-two](http://i.imgur.com/FIEDJbI.png)

## Setup
* Create `~/.config/polybar/tempcores.sh` script
```bash
#!/bin/bash

# fork from Per-core temperatures :
# https://github.com/jaagr/polybar/wiki/User-contributed-modules#per-core-temperatures

# Get information from cores temp thanks to sensors
rawData=$( sensors | grep Core | awk '{print substr($3, 2, length($3)-5)}' )
tempCore=($rawData)

# Define constants :
degree="°C"
temperaturesValues=(30 40 55 80 100 200)
temperaturesColors=("#6bff49" "#f4cb24" "#ff8819" "#ff3205" "#f40202" "#ef02db")
temperaturesIcons=(     )

for iCore in ${!tempCore[*]}
do
    for iTemp in ${!temperaturesValues[*]}
    do
        if (( "${tempCore[$iCore]}" < "${temperaturesValues[$iTemp]}"  )); then
            tmpEcho="%{F${temperaturesColors[$iTemp]}}${tempCore[$iCore]}$degree%{F-}"
            finalEcho="$finalEcho $tmpEcho"
            break
        fi
    done
    total=$(( ${tempCore[$iCore]} + total ));
done

sum=$(( $total/${#tempCore[*]} ))

for iTemp in ${!temperaturesValues[*]}
do
    if (( "$sum" < "${temperaturesValues[$iTemp]}" )); then
        ## Decide if you want the icon colored too, default isn't
        #tmpEcho="%{F${temperaturesColors[$iTemp]}}${temperaturesIcons[$iTemp]}%{F-}"
        tmpEcho="${temperaturesIcons[$iTemp]}"
        finalEcho="$tmpEcho $finalEcho"
        break
    fi
done

echo $finalEcho
```
## Module
```ini
[module/coretemps]
type = custom/script
interval = 1
exec-if = sensors
exec = ~/.config/polybar/tempcores.sh
```

----------------------------------------

# Gmail
![preview](https://github.com/vyachkonovalov/polybar-gmail/raw/master/preview.png)

## Dependencies

```sh
sudo pip install --upgrade google-api-python-client
```

**Font Awesome** - for email badge

**canberra-gtk-play** - for new email sound

## Setup

```sh
cd ~/.config/polybar
curl -LO https://github.com/vyachkonovalov/polybar-gmail/archive/master.tar.gz
tar zxf master.tar.gz && rm master.tar.gz
mv polybar-gmail-master gmail
```

and obtain/refresh credentials

```sh
~/.config/polybar/gmail/auth.py
```

## Module
```ini
[module/gmail]
type = custom/script
exec = ~/.config/polybar/gmail/launch.py
tail = true
click-left = xdg-open https://mail.google.com
```

## Attention

You can customize the badge, color and turn off sound, more info [here](https://github.com/vyachkonovalov/polybar-gmail#script-arguments)

----------------------------------------

# Unread mail (IMAP)
![mail](http://i.imgur.com/NOOU5hG.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create `~/.config/polybar/mail` script
```python
#!/usr/bin/python

import imaplib
obj = imaplib.IMAP4_SSL('imap.gmail.com',993)
obj.login('email','pass') # write your email and password
obj.select()
print(len(obj.search(None, 'UnSeen')[1][0].split()))
```

## Module
```ini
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
# Reddit
![reddit](http://i.imgur.com/FU95bSK.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* Reddit Inbox JSON Link

## Setup
* Create `~/.config/polybar/reddit.sh` script
```bash
#!/bin/bash

# Type Reddit JSON URL from
# https://www.reddit.com/prefs/feeds/
# Click "your inbox" > "unread messages" > "JSON" and copy the link

url='your url here'

# Set prefix icon

icon=' '

# Set prefix icon color with and without unread messages
unreadColor='#e06c75'
readColor='#e0e0e0'

unread=$(curl -s -A "Linux:com.ss132ikl.polybarinbox:v1.0.0 by /u/132ikl" $url | jq '.["data"]["children"] | length ')
(( "$unread" > "0" )) && echo "%{F$unreadColor}$icon $unread" || echo "%{F$readColor}$icon $unread"
```

## Module
```ini
[module/reddit]
type = custom/script
interval = 10
format = <label>
exec = ~/.config/polybar/reddit.sh
click-left = xdg-open https://reddit.com/message/unread & disown
```
----------------------------------------
# Chess.com
![Chess](http://i.imgur.com/sfscGIC.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* Chess.com Account

## Setup
* Create `~/.config/polybar/chess.sh` script
```bash
#!/bin/bash

# Types your chess.com username
username='your username here'

# Set prefix icon

icon='♟ '

# Set prefix icon color with and without unread messages
gamesColor='#e06c75'
noGamesColor='#e0e0e0'

games=$(curl -s "https://api.chess.com/pub/player/$username/games/to-move" | jq ".[] | length")
(( "$games" > "0" )) && echo "%{F$gamesColor}$icon $games" || echo "%{F$noGamesColor}$icon $games"
```

## Module
```ini
[module/chess]
type = custom/script
interval = 10
format = <label>
exec = ~/.config/polybar/chess.sh
click-left = xdg-open https://www.chess.com/goto_ready_game & disown
```

----------------------------------------

# Dropbox

## Dependencies
**Dropbox**

**Font Awesome** - for dropbox icon

## Setup
* Create `~/.config/polybar/dropbox` script

```sh
#!/usr/bin/env sh
# polybar Dropbox module by github.com/ylwghst
# Feel free to use, share or change it without any restrictions

# These can be changed to hex codes of your favourite colours
colorRunning="#dfdfdf"
colorStopped="#555"

pid=`pgrep -x "dropbox"`

function isRunning {
  if pgrep -x "dropbox" > /dev/null; then
    return 0
  fi
    return 1
}

if [[ $# -gt 0 ]]; then
  case "$1" in
      toggle)
          if isRunning; then
              kill $pid; exit 0
          fi
          (dropbox &);
          ;;
          *)
              echo 'error: wrong argument'; exit 1
          ;;
  esac
fi

if isRunning; then
    echo "%{F$colorRunning}%{F-}"; exit 0
fi
echo "%{F$colorStopped}%{F-}"
exit 0
```

## Module
```ini
[module/dropbox]
type = custom/script
exec = ~/.config/polybar/dropbox
interval = 1
label = %output%
format = <label>
click-left = ~/.config/polybar/dropbox toggle
tail = true
```

----------------------------------------

# Weather
![weather](http://i.imgur.com/RsIIphP.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* An OpenWeatherMap API key [available here](https://openweathermap.org/appid).

## Setup
* Create `~/.config/polybar/weather` script
```python

#!/bin/python
# -*- coding: utf-8 -*-

import requests

CITY = "Insert your city code (found in URL)"
API_KEY = "Insert OpenWeatherMap API key"
UNITS = "Insert your units (Default: Kelvin, Options: Metric, Imperial)"
UNIT_KEY = "Insert your Unit Key(K, C, F)"

REQ = requests.get("http://api.openweathermap.org/data/2.5/weather?id={}&appid={}&units={}".format(CITY, API_KEY, UNITS))
try:
    # HTTP CODE = OK
    if REQ.status_code == 200:
        CURRENT = REQ.json()["weather"][0]["description"].capitalize()
        TEMP = int(float(REQ.json()["main"]["temp"]))
        print("{}, {} °{}".format(CURRENT, TEMP, UNIT_KEY))
    else:
        print("Error: BAD HTTP STATUS CODE " + str(REQ.status_code))
except (ValueError, IOError):
    print("Error: Unable print the data")
```

## Module
```ini
[module/weather]
type = custom/script
interval = 10
format = <label>
format-prefix = " "
format-prefix-foreground = ${colors.foreground-alt}
exec = ~/.config/polybar/weather
```

----------------------------------------
# Weather Icons
Fork of Weather module which displays icons rather than (or along with) a description.

![weathericons](https://i.imgur.com/zK4WW2G.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* An OpenWeatherMap API key [available here](https://openweathermap.org/appid).

## Setup
* Create `~/.config/polybar/weathericons` script
```python
#!/bin/python
# -*- coding: utf-8 -*-

import requests
import datetime

CITY = "Insert your city code (found in URL)"
API_KEY = "Insert OpenWeatherMap API key"
UNITS = "Insert your units (Default: Kelvin, Options: Metric, Imperial)"
UNIT_KEY = "Insert your Unit Key(K, C, F)"

REQ = requests.get("http://api.openweathermap.org/data/2.5/weather?id={}&appid={}&units={}".format(CITY, API_KEY, UNITS))
try:
    # HTTP CODE = OK
    if REQ.status_code == 200:
        CURRENT = REQ.json()["weather"][0]["description"].capitalize()
        ID = int(float(REQ.json()["weather"][0]["id"]))
        TEMP = int(float(REQ.json()["main"]["temp"]))
        HOUR = datetime.datetime.now().hour
    else:
        print("Error: BAD HTTP STATUS CODE " + str(REQ.status_code))
except (ValueError, IOError):
    print("Error: Unable print the data")

if ID >= 200 and ID <= 232:
    ICON = ""
elif ID >= 310 and ID <= 531:
    ICON = ""
elif ID >= 600 and ID <= 622:
    ICON = ""
elif ID >= 701 and ID <= 761:
    ICON = ""
elif ID >= 801 and ID <= 804:
    if HOUR >= 6 and HOUR <= 19:
        ICON = ""
    else:
        ICON = ""
elif ID >= 900 and ID <= 902 or ID >= 957 and ID <= 962:
	ICON = ""
elif ID == 903 or ID == 906:
	ICON = ""
elif ID == 904:
	ICON = "" 
elif ID == 905 or ID >= 951 and ID <= 956:
	ICON = ""
else:
    if HOUR >= 6 and HOUR <= 19:
        ICON = ""
    else:
        ICON = ""
print("%%{F#555}%s %%{F-}%i °%s" % (ICON, TEMP, UNIT_KEY)) # Icon without description
#print("%%{F#555}%s %%{F-}%s, %i °%s" % (ICON, CURRENT, TEMP, UNIT_KEY)) # Icon with description
```
## Module
```ini
[module/weathericons]
type = custom/script
interval = 10
format = <label>
exec = ~/.config/polybar/weathericons
```

----------------------------------------
# Redshift
![redshift](http://i.imgur.com/Qbd09T0.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* [redshift](http://jonls.dk/redshift/)

## Setup
* Create `~/.config/polybar/redshift.sh` script
```bash
#!/bin/bash

# Specifying the icon(s) in the script
# This allows us to change its appearance conditionally
icon=""

pgrep -x redshift &> /dev/null
if [[ $? -eq 0 ]]; then
    temp=$(redshift -p 2>/dev/null | grep temp | cut -d' ' -f3)
    temp=${temp//K/}
fi

# OPTIONAL: Append ' ${temp}K' after $icon
if [[ -z $temp ]]; then
    echo "%{F#65737E}$icon"       # Greyed out (not running)
elif [[ $temp -ge 5000 ]]; then
    echo "%{F#8FA1B3}$icon"       # Blue
elif [[ $temp -ge 4000 ]]; then
    echo "%{F#EBCB8B}$icon"       # Yellow
else
    echo "%{F#D08770}$icon"       # Orange
fi

```

## Module
```ini
[module/redshift]
type = custom/script
interval = 5

exec = ~/.config/polybar/redshift.sh
```

----------------------------------------

# Hamster Time Tracker
![hamster](http://i.imgur.com/M0GAdSn.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* [hamster-time-tracker](https://projecthamster.wordpress.com/)

Note: Not yet tried with the new [Project Hamster Reboot](http://projecthamster.org/project-hamster-reboot.html).

## Setup
* Create `~/.config/polybar/hamster.sh` script
```bash
#!/bin/bash

activity=$(hamster current 2> /dev/null | cut -d' ' -f 3- | sed 's/@.* / - /')

# Foreground color formatting tags are optional
if [[ -n $activity ]]; then
    echo "%{F#B48EAD}$activity"    # Match icon color
else
    echo "%{F#65737E}No Activity"  # Greyed out
fi
```

## Module
```ini
[module/hamster]
type = custom/script
interval = 2

exec = ~/.config/polybar/hamster.sh

format-prefix = " "
format-prefix-foreground = ${colors.magenta}
```

----------------------------------------

# Music Player - Basic track info (MPRIS)
![mpris](http://i.imgur.com/3W0zAtq.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)
* [playerctl](https://github.com/acrisci/playerctl)

## Setup
* Create `~/.config/polybar/mpris.sh` script
```bash
#!/bin/bash

# Specifying the icon(s) in the script
# This allows us to change its appearance conditionally
icon=""

player_status=$(playerctl status 2> /dev/null)
if [[ $? -eq 0 ]]; then
    metadata="$(playerctl metadata artist) - $(playerctl metadata title)"
fi

# Foreground color formatting tags are optional
if [[ $player_status = "Playing" ]]; then
    echo "%{F#D08770}$icon $metadata"       # Orange when playing
elif [[ $player_status = "Paused" ]]; then
    echo "%{F#65737E}$icon $metadata"       # Greyed out info when paused
else
    echo "%{F#65737E}$icon"                 # Greyed out icon when stopped
fi
```

## Module
```ini
[module/music]
type = custom/script
interval = 2

label = %output:0:45:...%
exec = ~/.config/polybar/mpris.sh
click-left = playerctl previous
click-middle = playerctl play-pause
click-right = playerctl next
```

----------------------------------------

# qmmp - info & control
![qmmp](http://i.imgur.com/KBfpCYT.png)

## Setup
* Create `~/.config/polybar/qmmp.sh` script
```bash
#!/bin/bash
status=`qmmp --nowplaying '%p - %t'`
if [[ $status == "-" ]]
then
    echo "Stopped"
else
    echo "$status"
fi
```

## Module
```ini
[module/qmmp]
type = custom/script
exec = ~/.config/polybar/qmmp.sh
exec-if = pgrep -x qmmp
click-left = qmmp -t
click-right = qmmp --next
interval = 5
```

----------------------------------------

# Pomodoro timer
![pomodoro_running](https://i.imgur.com/Ruyo7ZL.png)

## Dependencies
* [aur:pymodoro-git](https://aur.archlinux.org/packages/pymodoro-git/)
* [aur:nerd-fonts-complete](https://aur.archlinux.org/packages/nerd-fonts-complete/) Optional to get nice looking glyphs

## Setup
* Modify the following module to your needs, the command line parameters for the exec line can be found in pymodoro repo
* Change the icons to your needs (the commented exec uses the pomicons glyphs as in the Nerd fonts collection)

## Module
```ini
[module/pomodoro]
type = custom/script
; Use pomodoro glyphs in Nerd fonts
; exec = pymodoro --break-prefix " " --pomodoro-prefix " " --pomodoro  --empty  --break  --length 5
; Use default symbols
exec = pymodoro --length 5
label = %output%
tail = true
interval = 0
; Start or reset the timer
click-left = if [ -e ~/.pomodoro_session ]; then rm ~/.pomodoro_session; else echo "25 5" > ~/.pomodoro_session; fi
; Increase pomodoro time
click-right = echo "$((`cut .pomodoro_session -d ' ' -f 1`+5)) 5" > .pomodoro_session
; Reduce pomodoro time
click-middle = echo "$((`cut .pomodoro_session -d ' ' -f 1`-5)) 5" > .pomodoro_session
```
## Usage
* Left click starts or stops/resets the timer
* Right click increases the pomodoro time by 5 minutes
* Middle click decreases the pomodoro time by 5 minutes

----------------------------------------

# Trash
![trash](http://i.imgur.com/meMb27p.png)

## Dependencies
* Sound event "trash-empty.oga" (if want)
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create `~/.config/polybar/trash` script
```bash
#!/bin/bash

TRASH_DIRECTORY="${BLOCK_INSTANCE}"

if [[ "${TRASH_DIRECTORY}" = "" ]]; then
  TRASH_DIRECTORY="${XDG_DATA_HOME:-${HOME}/.local/share}/Trash"
fi

# Left click
if [[ "${BLOCK_BUTTON}" -eq 1 ]]; then
  xdg-open "${TRASH_DIRECTORY}/files"
# Right click
elif [[ "${BLOCK_BUTTON}" -eq 3 ]]; then
  # Delete all files permanently (unlink them)
  rm -r "${TRASH_DIRECTORY}/files"
  rm -r "${TRASH_DIRECTORY}/info"
  exec paplay ~/.sounds/freedesktop/stereo/trash-empty.oga
  # Create new directory
  mkdir "${TRASH_DIRECTORY}/files"
  mkdir "${TRASH_DIRECTORY}/info"
fi

TRASH_COUNT=$(ls -U -1 "${TRASH_DIRECTORY}/files" | wc -l)

URGENT_VALUE=30

echo "${TRASH_COUNT}"
echo "${TRASH_COUNT}"
echo ""

if [[ "${TRASH_COUNT}" -ge "${URGENT_VALUE}" ]]; then
  exit 31
fi
```

## Module
```ini
[module/trash]
interval = 1
type = custom/script
exec = ~/.config/polybar/trash
format-prefix = " "
click-right = rm -rf ~/.local/share/Trash/files/* ;exec paplay ~/.sounds/freedesktop/stereo/trash-empty.oga
click-left = pcmanfm ~/.local/share/Trash/files
```

## How it works
* Click-left open trash
* Click-right clean the trash

----------------------------------------

# Bitcoin
![bitcoin](https://i.imgur.com/ujzMySF.png)

## Dependencies
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/)

## Setup
* Create `~/.config/polybar/bitcoin` script
```python
#!/usr/bin/env python3

import requests

r = requests.get('https://api.kraken.com/0/public/Ticker?pair=BTCEUR');
ticker = r.json()

print('%.2f€' % float(ticker['result']['XXBTZEUR']['c'][0]))
```

## Module
```ini
[module/bitcoin]
type = custom/script
interval = 10
format = <label>
format-prefix = " "
tail = true
format-prefix-foreground = ${colors.foreground-alt}
exec = ~/.config/polybar/bitcoin
```

----------------------------------------

# pulseaudio volume

## Dependencies
* extra/pulseaudio
* extra/libpulse
* optional: extra/pavucontrol

## Setup
* Create `~/.config/polybar/pavolume.sh` script  (slightly changed work of [Chris Frye](https://customlinux.blogspot.ru/2013/02/pavolumesh-control-active-sink-volume.html))
```bash
#!/usr/bin/env bash

# finds the active sink for pulse audio and increments the volume. useful when you have multiple audio outputs and have a key bound to vol-up and down

osd='no'
inc='2'
capvol='no'
maxvol='200'
autosync='yes'

# Muted status
# yes: muted
# no : not muted
curStatus="no"
active_sink=""
limit=$((100 - inc))
maxlimit=$((maxvol - inc))

reloadSink() {
    active_sink=$(pacmd list-sinks | awk '/* index:/{print $3}')
}

function volUp {

    getCurVol

    if [ "$capvol" = 'yes' ]
    then
        if [ "$curVol" -le 100 ] && [ "$curVol" -ge "$limit" ]
        then
            pactl set-sink-volume "$active_sink" -- 100%
        elif [ "$curVol" -lt "$limit" ]
        then
            pactl set-sink-volume "$active_sink" -- "+$inc%"
        fi
    elif [ "$curVol" -le "$maxvol" ] && [ "$curVol" -ge "$maxlimit" ]
    then
        pactl set-sink-volume "$active_sink" "$maxvol%"
    elif [ "$curVol" -lt "$maxlimit" ]
    then
        pactl set-sink-volume "$active_sink" "+$inc%"
    fi

    getCurVol

    if [ ${osd} = 'yes' ]
    then
        qdbus org.kde.kded /modules/kosd showVolume "$curVol" 0
    fi

    if [ ${autosync} = 'yes' ]
    then
        volSync
    fi
}

function volDown {

    pactl set-sink-volume "$active_sink" "-$inc%"
    getCurVol

    if [ ${osd} = 'yes' ]
    then
        qdbus org.kde.kded /modules/kosd showVolume "$curVol" 0
    fi

    if [ ${autosync} = 'yes' ]
    then
        volSync
    fi

}

function getSinkInputs {
    input_array=$(pacmd list-sink-inputs | grep -B 4 "sink: $1 " | awk '/index:/{print $2}')
}

function volSync {
    getSinkInputs "$active_sink"
    getCurVol

    for each in $input_array
    do
        pactl set-sink-input-volume "$each" "$curVol%"
    done
}

function getCurVol {
    curVol=$(pacmd list-sinks | grep -A 15 "index: $active_sink$" | grep 'volume:' | grep -E -v 'base volume:' | awk -F : '{print $3}' | grep -o -P '.{0,3}%'| sed s/.$// | tr -d ' ')
}

function volMute {
    case "$1" in
        mute)
            pactl set-sink-mute "$active_sink" 1
            curVol=0
            status=1
            ;;
        unmute)
            pactl set-sink-mute "$active_sink" 0
            getCurVol
            status=0
            ;;
    esac

    if [ ${osd} = 'yes' ]
    then
        qdbus org.kde.kded /modules/kosd showVolume ${curVol} ${status}
    fi

}

function volMuteStatus {
    curStatus=$(pacmd list-sinks | grep -A 15 "index: $active_sink$" | awk '/muted/{ print $2}')
}

# Prints output for bar
# Listens for events for fast update speed
function listen {
    firstrun=0

    pactl subscribe 2>/dev/null | {
        while true; do
            {
                # If this is the first time just continue
                # and print the current state
                # Otherwise wait for events
                # This is to prevent the module being empty until
                # an event occurs
                if [ $firstrun -eq 0 ]
                then
                    firstrun=1
                else
                    read -r event || break
                    if ! echo "$event" | grep -e "on card" -e "on sink"
                    then
                        # Avoid double events
                        continue
                    fi
                fi
            } &>/dev/null
            output
        done
    }
}

function output() {
    reloadSink
    getCurVol
    volMuteStatus
    if [ "${curStatus}" = 'yes' ]
    then
        echo " $curVol%"
    else
        echo " $curVol%"
    fi
} #}}}

reloadSink
case "$1" in
    --up)
        volUp
        ;;
    --down)
        volDown
        ;;
    --togmute)
        volMuteStatus
        if [ "$curStatus" = 'yes' ]
        then
            volMute unmute
        else
            volMute mute
        fi
        ;;
    --mute)
        volMute mute
        ;;
    --unmute)
        volMute unmute
        ;;
    --sync)
        volSync
        ;;
    --listen)
        # Listen for changes and immediately create new output for the bar
        # This is faster than having the script on an interval
        listen
        ;;
    *)
        # By default print output for bar
        output
        ;;
esac
```

## Module
```ini
[module/pavolume]
type = custom/script
interval = 2
label = %output%
exec = ~/.config/polybar/pavolume.sh
exec-if = pacmd list-sinks | grep -q available
click-right = exec pavucontrol
click-left = ~/.config/polybar/pavolume.sh --togmute
scroll-up = ~/.config/polybar/pavolume.sh --up
scroll-down = ~/.config/polybar/pavolume.sh --down
```

Alternatively, if you want to use the `--listen` argument, you have to tail the output:
```ini
[module/pavolume]
type = custom/script
tail = true
label = %output%
exec = ~/.config/polybar/pavolume.sh --listen
click-right = exec pavucontrol
click-left = ~/.config/polybar/pavolume.sh --togmute
scroll-up = ~/.config/polybar/pavolume.sh --up
scroll-down = ~/.config/polybar/pavolume.sh --down
```

----------------------------------------

# moc - info & control
![mocp](https://i.imgur.com/cIcVcxy.png)

## Setup
* Create `~/.config/polybar/mocp` script
```python
#!/usr/bin/python

import subprocess

song = stdoutdata = subprocess.getoutput("mocp -Q %song")
album = stdoutdata = subprocess.getoutput("mocp -Q %album")
artist = stdoutdata = subprocess.getoutput("mocp -Q %artist")
print(song + " by " + artist + " on " + album)

```

## Module
```ini
[module/mocp]
type = custom/script
interval = 1
format = <label>
format-prefix = "  "
exec = ~/.config/polybar/mocp
click-left = mocp -f
click-right = mocp -r
click-middle = mocp -P
```

## How it works
* Click-left Next song in playlist
* Click-right Previous song in playlist
* Middle-Click Pause MoC

----------------------------------------

# anews
##  Show most recent archlinux news item
![anews](http://i.imgur.com/FKZcpb6.png)

## Dependencies
* [python-feedparser](https://github.com/kurtmckee/feedparser//)


## Setup
* Create `~/.config/polybar/anews.py` script
```python
#!/usr/bin/python
# Depends on python-feedparser
# Read Arch Linux RSS news;

import feedparser
from subprocess import call
import re
import textwrap


d = feedparser.parse("https://www.archlinux.org/feeds/news/")

for f in range(0,1):
    print( d.entries[f].title, )
    xy = d.entries[f].title
```
* Then `chmod +x ~/.config/polybar/anews.py`
## Module
```ini
[module/anews]
type = custom/script
interval = 1200
format = <label>
format-underline = #0a6cf5
label = "%output%"
exec = .config/polybar/anews.py
```

----------------------------------------

# Compton

## Dependencies
* [compton](https://github.com/chjj/compton)

## Description
A simple script that allows you to toggle Compton and shows if it is running

## Setup
Create two scrips:
* ~/.config/polybar/compton.sh
```bash
#!/bin/sh

#The icon that would change color
icon=""

if pgrep -x "compton" > /dev/null
then
	echo "%{F#00AF02}$icon" #Green
else
	echo "%{F#65737E}$icon" #Gray
fi
```

* ~/.config/polybar/compton-toggle.sh
```bash
#!/bin/sh

#The command for starting compton
#always keep the -b argument!
COMPTON="compton -b --vsync drm --paint-on-overlay"

if pgrep -x "compton" > /dev/null
then
	killall compton
else
	$COMPTON
fi
```

## Module
```ini
[module/compton]
type = custom/script

exec = ~/.config/polybar/compton.sh
click-left = ~/.config/polybar/compton-toggle.sh
interval = 5
```

# cmus
![cmus module](http://i.imgur.com/DhnQFrC.png)

## Dependencies
* [cmus](http://cmus.github.io/)

## Setup
Create `~/.config/polybar/cmus.sh` script. The script prepends a 0, to keep the total output length constant.

```bash
#!/bin/bash

cmusstatus=$(cmus-remote -C status)
grep position <<< "$cmusstatus" 1>/dev/null 2>&1
if [ ! $? -eq 0 ]; then exit; fi

strindex() {
  x="${1%%$2*}"
  [[ "$x" = "$1" ]] && echo -1 || echo "${#x}"
}

prepend_zero () {
    seq -f "%02g" $1 $1
}

get_all_but_first() {
  shift
  echo "$@"
}

get_stat() {
  line=$(grep "$1" -m 1 <<< "$cmusstatus")
  a=$(strindex "$line" "$1")
  sub="${line:a}"
  echo "$(get_all_but_first $sub)"
}

min_sec_from_sec() {
  echo -n "$(prepend_zero $(($1 / 60))):$(prepend_zero $(($1 % 60)))"
}

echo -n "$(get_stat artist)  -  $(get_stat title)  [$(min_sec_from_sec $(get_stat position)) / $(min_sec_from_sec $(get_stat duration))]"
```

## Module
```ini
[module/cmus]
type = custom/script

exec = sh ~/.config/polybar/cmus.sh
exec-if = pgrep -x cmus
interval = 1

click-left = cmus-remote --pause
click-right = cmus-remote --stop
```

----------------------------------------

# mpv

## Dependencies
* [mpv](https://mpv.io/)

## Setup
Create `~/.config/polybar/mpv.sh` script.

```bash
#!/bin/bash
ARTIST=$(ps -u | less | grep -v vim | grep -v grep | grep 'mpv' | head -n1 | cut -d '-' -f 3- | cut -d ' ' -f 2- | cut -d '-' -f -1 | head -c -2)
SONG=$(ps -u | less | grep -v vim | grep -v grep | grep 'mpv' | head -n1 | cut -d '-' -f 3- | cut -d ' ' -f 2- | cut -d '-' -f -2 | cut -d '-' -f 2- | tail -c +2)

FULL=$(ps -u | less | grep -v vim | grep -v grep | grep 'mpv' | head -n1 | cut -d '-' -f 3- | cut -d ' ' -f 2- | cut -d '-' -f -2 | head -c -2)

#echo -n "$ARTIST - $SONG"
echo -n "$FULL"
```

## Module
```ini
[module/mpv]
type = custom/script

exec = sh ~/.config/polybar/mpv.sh
exec-if = pgrep -x mpv
interval = 1

format = <label>
label = %output%
```

----------------------------------------

# Bluetooth

## Description
A script that shows if the bluetooth is on or off

## Setup
* Create `~/.config/polybar/bluetooth.sh` script
```bash
#!/bin/bash

icon_enabled=""
icon_disabled=""
status=`systemctl is-active bluetooth.service`

if [ $status == "active" ]
then
	echo "$icon_enabled"
else
	echo "$icon_disabled"
fi
```

## Module
```ini
[module/bluetooth]
type = custom/script
interval = 5

exec = ~/.config/polybar/bluetooth.sh
```

----------------------------------------

# Kernel version

## Description
A script that shows the kernel version

## Module
```ini
[module/kernel]
type = custom/script
exec = uname -r
tail = false
interval = 1024
```

----------------------------------------
# CPU Load

## Description
A script to show cpu load

## Script
* Create `~/.config/polybar/cpuload.sh` script
```bash
#!/usr/bin/env bash

uptime | grep -ohe 'load average[s:][: ].*' | sed 's/,//g' | awk '{print $3" "$4" "$5}'

```

## Module
```ini
[module/cpuload]
type = custom/script
interval = 5
format-underline = #f90000
exec = ~/.config/polybar/cpuload.sh

```

-------------------------------------

# Battery through TLP - supporting de facto multiple batteries
![battery tlp module](https://i.imgur.com/Fxa1asg.png)

## Description

In order to support dual batteries and benefit from [TLP](http://linrunner.de/en/tlp/tlp.html)'s more precise information about them (percentage is computed with respect to capacity). Note that the icon doesn't change (as you may have guessed with the minimal code provided).

You may need to add `tlp-stat` command to the sudoers's NOPASSWD of your user(s): `user ALL=(ALL) NOPASSWD: /usr/bin/tlp-stat`

## Module
```ini
[module/battery-tlp]
type = custom/script
exec = "sudo tlp-stat -b | tail -2 | head -n 1 | tr -d -c '[:digit:],.'"
format = "  <label>% "
interval = 30

```
----------------------------------------
# Claudius

## Description
A tiny module to report the state of claudius, the alternative filepicker for Discord.

Left click launches claudius, right click closes it.
In case of a different location of the claudius script, add it to your $PATH or change `click-left` to match the full path to the executable.

## Module
```ini
[module/claudius]
type = custom/script
exec = pgrep -a python | grep 'claudius' &> /dev/null && echo "Claudius: ON" || echo "Claudius: OFF"
interval = 3
click-left = claudius &
click-right = pkill -f claudius
```
----------------------------------------
# USB
![usb](https://i.imgur.com/ofEA6El.png)

## Dependencies (optional)
* [aur: ttf-font-awesome](https://aur.archlinux.org/packages/ttf-font-awesome/) for the USB icon.
* [udisks2](https://www.archlinux.org/packages/?name=udisks2) with [udiskie](https://www.archlinux.org/packages/?name=udiskie) to unmount everything on left click.

## Description
A shell script which displays the current mounted devices with their free space.

The default path of the mounted devices is `/media`, it can be changed by passing your directory (for example `/media/$USER`) as argument.

In order to avoid duplicate icons, it is recommended to launch the mount helper without the tray icon.
For udiskie, launch it (for example in ~/.xinitrc) with `udiskie -aT &`.

## Setup
* Create `~/.config/polybar/usb.sh` script.
```bash
#!/bin/sh

# The USB symbol from ttf-font-awesome
sym=""
# The default directory
dir="/media"

if [ $# -ne 0 ]; then
  dir="${1%/}"
fi

for f in `ls $dir`; do
  # Outputs the size of the filesystem. 'avail' outputs available space,
  # it can be changed for 'size', 'used'... See man df for more information.
  size=`df --output=avail -h $dir/$f | tail -1`
  size="${size:1}B"
  res="$res$sym $f ($size)  "
done

echo "${res%*  }"
```

## Module
```ini
[module/usb]
type = custom/script
interval = 10
; Could be exec = ~/.config/polybar/usb.sh /media/$USER
exec = ~/.config/polybar/usb.sh
; Unmount every devices on click
click-left = udiskie-umount -a
label = "%output:0:80%"
format = "<label>"
```
----------------------------------------
# Uptime

## Description
A shell script which displays the output of `uptime --pretty` in a minimal fashion.

The default output of `uptime --pretty` is formatted as `up 2 days, 1 hour, 35 minutes`. This is fairly verbose for something like a status bar where space is precious. Therefore, this script utilizes `sed` to change this output to something more minimal:  

`2d 1h 35m`  

If you wish to prefix this output with text such as `"Uptime: "`, you can easily do so by adding `format-prefix = "Uptime: "` to the module section.

## Setup
* Create `~/.config/polybar/uptime.sh` script.
```bash
#!/bin/bash

uptime --pretty | sed 's/up //' | sed 's/\ years\?,/y/' | sed 's/\ days\?,/d/' | sed 's/\ hours\?,\?/h/' | sed 's/\ minutes\?/m/'
```

## Module
```ini
[module/uptime]
type = custom/script
interval = 30
exec = ~/.config/polybar/uptime.sh
label = %output%
format = <label>
```

# XMonad
![](https://i.imgur.com/fsZd7gW.png)

## Description

This plugin contains two modules, one for displaying workspaces and one for displaying title of current window. The communication between XMonad and polybar is done by named pipes to achieve speed and memory efficiency.

## Module

```ini
[module/xmonad-workspaces]
type = custom/script
exec = tail -F /tmp/.xmonad-workspace-log
exec-if = [ -p /tmp/.xmonad-workspace-log ]
tail = true

[module/xmonad-title]
type = custom/script
exec = tail -F /tmp/.xmonad-title-log
exec-if = [ -p /tmp/.xmonad-title-log ]
tail = true
``` 

## Setup

Edit `~/.xmonad/xmonad.hs`:

```haskell
import Data.List (sortBy)
import Data.Function (on)
import Control.Monad (forM_, join)
import qualified XMonad.StackSet as W

main = do
  forM_ [".xmonad-workspace-log", ".xmonad-title-log"] $ \file -> do
    safeSpawn "mkfifo" ["/tmp/" ++ file]

  let myConf = def
        { ...
        , logHook         = eventLogHook
        , ...
        }

eventLogHook = do
  winset <- gets windowset
  title <- maybe (return "") (fmap show . getName) . W.peek $ winset
  let currWs = W.currentTag winset
  let wss = map W.tag $ W.workspaces winset
  let wsStr = join $ map (fmt currWs) $ sort' wss

  io $ appendFile "/tmp/.xmonad-title-log" (title ++ "\n")
  io $ appendFile "/tmp/.xmonad-workspace-log" (wsStr ++ "\n")

  where fmt currWs ws
          | currWs == ws = "[" ++ ws ++ "]"
          | otherwise    = " " ++ ws ++ " "
        sort' = sortBy (compare `on` (!! 0))
```

You may adjust `eventLogHook` according to your preferences.