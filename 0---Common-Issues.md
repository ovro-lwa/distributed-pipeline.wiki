### No module named '_synthesismaskhandler'

`ModuleNotFoundError: No module named '_synthesismaskhandler'`

This is from casa6. Unsetting `LD_LIBRARY_PATH` with `unset LD_LIBRARY_PATH` should fix it. Or else make sure that no other casacore libraries are in `LD_LIBRARY_PATH`.

### `start_workers.py` succeeds but workers die immediately without anything written to log
Most likely it had trouble importing stuff in the `include` list in `proj/celery.py`. You can try running `celery -A orca.proj testworker@%h` from the pipenv+conda environment on a worker node to directly start the worker to see what errors it displays.