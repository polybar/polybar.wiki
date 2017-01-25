Make sure you read the [Configuration wiki page](https://github.com/jaagr/polybar/wiki/Configuration) on how to define the list of fonts to use.

## Fonts
If you don't explicitly set the font-index for a tag, the bar will iterate the font list and pick the first one that is able to draw the character. [Read more on the wiki page about Formatting](https://github.com/jaagr/polybar/wiki/Formatting) about what tags that allow you to define a specific font index.

**NOTE**: The `-font` property is a 1-based index of available fonts (which means that 1 is the first font).

~~~dosini
[bar/example]
; font-N = <fontconfig pattern>;<vertical offset>
font-0 = "Tamsyn:pixelsize=12;0"
font-1 = "Roboto:size=11:weight=bold;2"
font-2 = "Noto Sans:size=11;1"

[module/example]
label-active = %token%

; This tells the bar to use Roboto when rendering the label
label-active-font = 2

; Using raw formatting tags, you can mix fonts.
; %{T3} tells the bar to use Noto Sans and %{T-} resets it to default.
label-inactive = %{T3}Inactive%{T-} %time%
~~~

When using icon fonts, you normally won't have to specify a font index because the other fonts probably doesn't contain the icon glyph. But in case the icon doesn't show up or the result looks odd, you should manually specify the font to be used.


## Freetype fonts
Polybar uses fontconfig to match font descriptions to a specific font. To make sure that the correct font gets loaded you can test your pattern using `fc-match`, for example:

~~~ sh
$ fc-match myfont:weight=bold:size=14
~~~

You can make fontconfig output the font results when launching the bar, using: 

~~~ sh
$ FC_DEBUG=1 polybar mybar ...
~~~


### Anti-aliasing
You might get better results for some fonts if you turn off antialiasing:

~~~ dosini
font-0 = "myfont:antialias=false"
~~~