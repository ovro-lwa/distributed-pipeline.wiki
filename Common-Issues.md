`ModuleNotFoundError: No module named '_synthesismaskhandler'`

This is from casa6. Unsetting `LD_LIBRARY_PATH` with `unset LD_LIBRARY_PATH` should fix it. Or else make sure that no other casacore libraries are in `LD_LIBRARY_PATH`.