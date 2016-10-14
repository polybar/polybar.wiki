When releasing 1.0.0 I decided to make a breaking change to the syntax used in the configuration. All occurences of colons are replaced with dashes. Why? Colons break ini syntax highlighters and linters and there isn't really a good reason for using them. It was just an unfortunate choice to use them to begin with.

Use [this script](https://raw.githubusercontent.com/jaagr/lemonbuddy/master/scripts/patch_dsl.sh) to patch your existing configuration files. For example:

~~~ sh
$ ./patch_dsl.sh $XDG_CONFIG_HOME/lemonbuddy/config
~~~

If the patch was successful you should have a patched config at `$XDG_CONFIG_HOME/lemonbuddy/config.patched`.

You can replace the old one with it.

Also note that the `.sh` extension has been dropped from `lemonbuddy_wrapper`.