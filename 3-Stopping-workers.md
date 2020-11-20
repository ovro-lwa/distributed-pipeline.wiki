# A graceful shutdown
A graceful shutdown will return reserved tasks to the queue, wait for ongoing tasks to finish, and then shut down the workers.

I haven't managed to translate this to a pdsh command. But basically on each node that has worker processes running, there is one worker that is designated as the "main" worker. It doesn't look any different in a `ps aux` call. But its pid is written in the file that we specify when we start the workers with the `--pidfile` argument. If you are using `start_workers.py`, then the pid file lives in `/var/run/celery/<queue-name>.pid. 

For example mine has `--pidfile=/var/run/celery/yuping.pid` so then I just do a `cat /var/run/celery/yuping.pid` and then `kill` the output of that.

**Update** pdsh command for this is: pdsh -w astm[04-12] “kill \\\`cat /var/run/celery/mmanders.pid\\\`”