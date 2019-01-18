❗️**Note:** This document is a work in progress and is extended as we go.


There is a `.editorconfig` file in the project root that defines some basic guidelines, mainly relating to indentation.

We loosely follow the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) with exceptions and important rules noted here.

## Comments
Use Doxygen `/** */` comments in front of functions, methods, types, members and classes:

```cpp
/**
 * Generates a config object from a config file
 *
 * For modularity the parsing and storing of the config is separated
 */
class config_parser {
...
  /**
   * Is used to resolve ${root...} references
   */
  string m_barname;
...
}
```

For all other comments use `//` for single-line and `/* */` for multi-line comments.

Your comments should describe the intent and purpose of your code, not necessarily what it does.

## Line Width
Lines should generally be held under 80 characters. This isn't a hard limit, but follow it if it seems reasonable in the current situation. No line should be longer than 120 characters.