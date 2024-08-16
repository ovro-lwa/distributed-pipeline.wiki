### No module named '_synthesismaskhandler'

`ModuleNotFoundError: No module named '_synthesismaskhandler'`

This is from casa6. Unsetting `LD_LIBRARY_PATH` with `unset LD_LIBRARY_PATH` should fix it. Or else make sure that no other casacore libraries are in `LD_LIBRARY_PATH`.

### `start_workers.py` succeeds but workers die immediately without anything written to log
Most likely it had trouble importing stuff in the `include` list in `proj/celery.py`. You can try running `celery -A orca.celery worker -n testworker --loglevel=INFO` from the pipenv+conda environment on a worker node to directly start the worker to see what errors it displays.

Also, check if your `.bashrc` says `. /opt/astro/env.sh`, comment it out. You'll most likely be fine without it. Ask Yuping for a `.bashrc` if anything is not working.

### Installing modules
If custom modules are not available to orca, then the `start_workers.py` will start, but not produce any logging or appear in flower. casa log files may appear. This may indicate an import error for the custom module. You can test with the debugging process described above (workers that immediately die).