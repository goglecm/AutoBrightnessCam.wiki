### Welcome to the AutoBrightnessCam wiki!

# Users

See **README** for general details.

The **fswebcam** dependency can be found online. For RPM based systems, any rpm should do the job.

The app uses **systemd**, so if you don't have **systemd**, you can write a script to start the installed aubrca binary at startup.

# Maintainers

## Notes

- So far, the development is done on RHEL 7. Using other systems for development may (or may not) work. If they don't work, one needs to make them work.

- **autotools** version 2.69 or above should be used (ideally).

## Coding

- Try to keep the same style as the rest of the edited source file.

- Lots of warnings are in place and none should be ignored, though if it doesn't make sense to keep all of them, remove some of them.

- The libs directory contains a set of modules. Each module has dependencies on other modules described in Makefile.am. There should, ideally, be no recursive dependencies.

## Testing

- **gtest-1.7** or above is required to run tests (via make check).

- Each module can (and should) be plugged into a gtest testsuite and all of its dependencies abstracted via fake dependencies (see src_test). gtest testsuites can also be created for fake dependencies.

- A module should be designed such that it can be plugged into a gtest testsuite. If it has some inconvenient system or header dependencies, consider creating another module abstracting those (i.e. abc_ioService module is used to r/w files).