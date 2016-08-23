## Install plugin
* Download [gocd-docker_pipeline_plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-docker-pipeline-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart the Go server.

## Add a task of **Docker plugin** type
A task of type **Docker plugin** needs to be added

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_add.JPG)

## Features

**The plugin can execute one or more of the docker login, build, push and run commands.**

**You can also multiple tag the images that are going to be built. There is also a tag postfix feature.**

**The plugin can be used with the Docker Hub or with a private repository. For using the Docker Hub, just let the _Registry URL_ field empty.**

## Other good to know info

**If build an image and let the _Username_ field empty, the image will be tagged with the _Registry username_ (if that's also empty, no username will appear in the image tag).**

The "triggers" for the commands are:
* docker login - fill in the _Registry username_ and _Registry password_ fields.
* docker build - fill in the _Image tag_ field.
* docker push - check _Push images_ (and also _Image tag_ needs to be filled, they go hand in hand).
* docker run - fill in the _Image_ field.

**The _Remove all images and containers_ option deletes ALL the images in containers (users who run, for example, their Go.CD server and agents in docker containers, beware !)**

More thorough information about every field can be found by using the plugin. Or, see the screenshots below:

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data1.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data2.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data3.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data4.JPG)

Using the example data used in the screenshots above, it will result in the following docker commands:

**Build command**: 

If you specify a dockerfile path and its name:

docker build -f example/path/Dockerfile -t registry.example.io/username_for_tagging/imagename example/path

If you do not specify a dockerfile path and its name:

docker build -f Dockerfile -t registry.example.io/username_for_tagging/imagename .

If you do not specify a username, it will use the username you provide in the _Registry username_ field.

**Login command**:

docker login --username=username_for_logging_in --password=password registry.example.io

**Push command**:

* docker push registry.example.io/username_for_tagging/imagename:imagetag1
* docker push registry.example.io/username_for_tagging/imagename:imagetag2
* docker push registry.example.io/username_for_tagging/imagename:imagetag3

Note: if you fill only the _Image tag 1_ field, it will only push the image with the tag you specified.