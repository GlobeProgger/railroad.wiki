if you get: 
> rake aborted, SQLite3::SQLException: table  "....." already exists

please run:

* rake db:drop
* rake db:create
* rake db:migrate

to clear databases