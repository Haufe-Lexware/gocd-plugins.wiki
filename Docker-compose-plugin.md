## Install plugin
* Download [gocd-docker_compose_plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-docker-compose-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart the Go server.

## Add a task of **Docker Compose** type
A task of type **Docker Compose** needs to be added.

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_compose_plugin_add.JPG)

## Features

**The plugin can execute docker compose build, pull, rm, stop, up commands.**

* Do NOT start any services - if checked, the _docker compose up_ command will NOT be executed.

* Force a 'build', even if *local* resources/files are NOT modified - if checked, the _docker compose build_ command will be executed.

* Force a 'build' WITHOUT using already cached layers - if checked, it will add a _--no-cache_ flag to the _docker compose build_ command.

* Remove volumes associated with containers - if checked, it will run the _docker compose stop_ command and then the _docker compose rm_ command with the _-f_ and _-v_ flags.

* Update images used in the docker-compose file - if checked, the _docker compose pull_ command will be run, along with the _--ignore-pull-failures_ flag.

* Force recreation of containers (e.g. For restarting init) - if checked, the _--force-recreate_ flag will be added to the _docker compose up_ command.

## Screenshots

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_compose_plugin_data1.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_compose_plugin_data2.JPG)