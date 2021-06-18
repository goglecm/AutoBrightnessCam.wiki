### Welcome to the AutoBrightnessCam wiki!

# Users

See **README** for general details.

The **fswebcam** dependency can be found online. For RPM based systems, any rpm should do the job.

The app uses **systemd**, so if you don't have **systemd**, you can write a script to start the installed aubrca binary at startup.

# Maintainers

## Notes

- So far, the development is done on RHEL 7/Fedora 32/33/34. CI is also done on Ubuntu 16. Using other systems for development may (or may not) work. If they don't work, one needs to make them work.

- **autotools** version 2.69 or above should be used. Also make sure to install `gcc`, `make`, `libtool`, `automake`. Any missing tools will make themselves known if you fail to build the app as described in the steps below.

- Use `autogen.sh` and `clean.sh` to regenerate or clean up the autotools files (which creates the `configure` script). This is needed if you change `configure.ac`.

- Optionally, use `vim_all_source.sh` to conveniently load all the sources in `vim` buffers. Feel free to create scripts for other editors (emacs, etc.).

- Note that the `configure` script has a couple of flags, described in `configure.ac`. Read that file as it has some very useful options.

- To enable logging, set the `#define ABC_LOGGING_ON 1` in the source (source/libs/inc/abc_logging....h). Or, even better, set the `--enable-debug` flag during `configure`. When the app (aubrca) is running, it will dump the logs in `log.log` in the directory it is run from. See the logging module header on how to change the logging location & the log file name. There are `#define`s for this.

## Building for development

`./clean.sh`

`./autogen.sh`

The above 2 commands should only be repeated if one changes `configure.ac`.

`mkdir build`

`mkdir install`

We will install the app in the `install` directory. Any directory can be used. If no prefix is used, `/` (root) is used and `sudo` may be required to install.

`cd build`

`../configure --prefix ../install --enable-debug`

To enable logging, see previous points.

To build:

`make -sj`

Run the tests:

`make -sj check`

`make -sj distcheck`

Install in the `../install` directory:

`make install`

To check what files/dirs have been created by the app:

`tree ../install`

To run the app locally:

`cd ../install/bin`

`sudo ./aubrca &`

To uninstall:

`make uninstall`

See README on how to install it in the "default" location rather than `../install`.


## Coding

- Try to keep the same style as the rest of the edited source file.

- Lots of warnings are in place and none should be ignored, though if it doesn't make sense to keep all of them, remove some of them.

- The libs directory contains a set of modules. Each module has dependencies on other modules described in `Makefile.am`. Recursive dependencies are strictly prohibited.

## Testing

- Each commit is submitted to Travis for CI. Append `[skip ci]` to the commit to skip running tests on commits to documentation.

- All tests should be run before making any pull requests are made. This is done via `make check`. Also to make sure we can build on other Linux distros, use `make distcheck`. Feel free to use `make -j` when building or running tests. See `build/source/test-suite.log` for the run results and for any error messages if any tests failed.

- If some tests fail, the executables for the different testsuites of tests are in the build directory under source/test_*. These can be run directly to narrow down on the failing tests. See the Makefile.am the check_PROGRAMS macro. It has all the different executables to run the testsuites.

- **gtest-1.7** or above is required to run tests (via make check).

- Each module can (and should) be plugged into a gtest testsuite and all of its dependencies abstracted via fake dependencies (located in src_test). This means that if a module wants to read a file (the dependency), the I/O module should be abstracted in a fake module (such as fake_abcIoService). These fake dependencies can also be tested using gtest testsuites.

- A module should be designed such that it can be plugged into a gtest testsuite. If it has some inconvenient system or header dependencies, consider creating another module abstracting those (i.e. abc_ioService module is used to r/w files).