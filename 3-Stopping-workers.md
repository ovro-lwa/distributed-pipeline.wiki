To stop the workers
```
pdsh -w astm[04-12] "pkill -15 -u pipeline -f 'celery worker'"
```
which sends the SIGTERM signal to processes belonging to user pipeline and containing string `celery worker`. Currently, if you make code changes that modifies either celery tasks or modules that celery tasks depend on, you would have to kill the workers and start them again. It seems like using the `watchdog` package can make the restart automatic, but it is not done yet.
