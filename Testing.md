Polybar uses [googletest](https://github.com/google/googletest/blob/master/googletest/docs/primer.md)
as its testing framework. Tests live in the `tests/` directory. They can be
enabled during cmake with `-DBUILD_TESTS=ON` and compiled with `make 
all_unit_tests`.

Each test gets its own executable in `build/tests`, which can be executed to run
a specific test.

Running all tests is preferably done with the following command:
```bash
GTEST_COLOR=1 CTEST_OUTPUT_ON_FAILURE=1 make test
```

This runs all available tests and prints the output in color for failed tests
only.

In master, there is now also the `check` target, so with `make check`, you can compile and run all tests with a single command. It also enables the `GTEST_COLOR=1` and `CTEST_OUTPUT_ON_FAILURE=1` options.

## Adding New Tests
All new tests need to be added to the `tests/CMakeLists.txt` file. Have a look
at the other unit tests in `tests/unit_tests` to see how to write tests for your
code.
