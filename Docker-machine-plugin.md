## Install plugin
* Download [gocd-docker_machine_plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-docker-machine-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart the Go server.

## Add a task of **Docker Machine** type
A task of type **Docker Machine** needs to be added.

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_add.JPG)

## Features

**The plugin can execute docker machine create, ls, rm, start commands.**

* Remove machine and/or configuration before creating a new one - if checked, the _docker-machine rm_ will be executed, along with the _--force_ flag.

**You can choose between three predefined drivers: generic, vmwarevsphere and azure. Each one comes with predefined values for some fields.**

## Screenshots

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data1.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data2.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data3.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data4.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data5.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_machine_plugin_data6.JPG)