## Install plugin
* Download [gocd-docker_pipeline_plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-docker-pipeline-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart the Go server.

## Add a task of **Docker pipeline plugin** type
A task of type **Docker pipeline plugin** needs to be added

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_add.JPG)

## Configuring the plugin
The plugin must be configured by entering some values in the following fields:

### --Clean before build--
* **Clean before build** - check if you want to perform a restart of the docker service, removal of all images and containers.

### --Build settings--
* **Image name** - the name of the image.

* **Docker file path and its name** - this is optional and should only be used if there are more than one dockerfile in your material or if the dockerfile is in one of the materials folders.

Note: The plugin also takes the registry name (for example: registry.example.io from https://registry.example.io/v2) and the _username_ from the **Tag settings** (if this field is empty, it takes the _username_ from **Login settings**) and constructs the tag as follows: registry.example.io/username/imagename

### --Tag settings--

* **Username** - it will precede the image name. **This is not the username which will be used in the docker login command !**

* **Image tag 1, 2, 3** - the tag of the images which will be pushed. Image tag 2 and Image tag 3 are optional.

### --Login settings--

* **Username** - the username which will be used in the docker login command.

* **Password** - the password which will be used in the docker login command.

* **E-mail adress** - the e-mail adress which will be used in the docker login command.

* **Registry URL for login** - the registry on which you are logging in and pushing.

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data1.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data2.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data3.JPG)

Using the example data used in the screenshots above, it will result in the following docker commands:

**Build command**: 

If you specify a dockerfile path and its name:

docker build --tag=registry.example.io/username_for_tagging/imagename --file=example/path/Dockerfile

If you do not specify a dockerfile path and its name:

docker build -t registry.example.io/username_for_tagging/imagename example/path

If you do not specify a username, it will use the username you provide in the _Login settings_ section.

**Login command**:

docker login --username=username_for_logging_in --password=password --email=example@email.com https://registry.example.io/v2

**Push command**:

* docker push registry.example.io/username_for_tagging/imagename:imagetag1
* docker push registry.example.io/username_for_tagging/imagename:imagetag2
* docker push registry.example.io/username_for_tagging/imagename:imagetag3

Note: if you fill only the _Image tag 1_ field, it will only push the image with the tag you specified.

### The plugin cleans up everything after execution, whether all the commands have been successfully executed or not (ALL THE IMAGES AND CONTAINERS, not just the images built or tagged using the plugin) !