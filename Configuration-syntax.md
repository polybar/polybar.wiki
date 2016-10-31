The configuration syntax is based on the `ini` file format.

## Basic
  ~~~ ini
  [section/name]
  str = My string
  ; Hint: Quote the value to keep the spaces
  str = "   My string"
  bool = true
  bool = on
  int = 10
  float = 10.0

  ; Lists sare defined using a 0-based index
  mylist-0 = value
  mylist-1 = value
  mylist-2 = value

~~~

## Referencing other values
~~~dosini
  ; You can reference a value in another section, using:
  key = ${name-of-section.key}

  ; Values in the same section can be referenced using:
  key = ${self.key}

  ; Values for a defined bar can be referenced using:
  key = ${bar/top.foreground}

  ; Values for the current bar can be referenced using:
  key = ${BAR.foreground}

 ; Environment variables can be referenced using:
  key = ${env:MY_VAR}

 ; Values in the X resources db can be referenced using:
  key = ${xrdb:NAME_OF_VALUEKEY}
  ~~~
The configuration syntax is based on the `ini` file format.

## Basic
  ~~~ ini
  [section/name]
  str = My string
  ; Hint: Quote the value to keep the spaces
  str = "   My string"
  bool = true
  bool = on
  int = 10
  float = 10.0

  ; Lists sare defined using a 0-based index
  mylist-0 = value
  mylist-1 = value
  mylist-2 = value
~~~

## Referencing other values
~~~dosini
  ; You can reference a value in another section, using:
  key = ${name-of-section.key}

  ; Values in the same section can be referenced using:
  key = ${self.key}

  ; Values for a defined bar can be referenced using:
  key = ${bar/top.foreground}

  ; Values for the current bar can be referenced using:
  key = ${BAR.foreground}

 ; Environment variables can be referenced using:
  key = ${env:MY_VAR}

 ; Values in the X resources db can be referenced using:
  key = ${xrdb:NAME_OF_VALUEKEY}
  ~~~

## Planned features
- Block inheritance
- File includes

Create an issue in case there's something you would like to change, request or discuss.