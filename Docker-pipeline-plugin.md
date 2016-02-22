## Install plugin
* Download [gocd-docker_pipeline_plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-docker-pipeline-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart the Go server.

## Add a task of **Docker pipeline plugin** type
A task of type **Docker pipeline plugin** needs to be added

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_add.JPG)

## Configuring the plugin
The plugin must be configured by entering some values in the following fields:
### --Build settings--
* **Registry** - this is optional, and it will precede the image name.
     For example, if Registry is set to registry.example.io and Image name is set to testdocker, the image name will be:
     registry.example.io/testdocker.

* **Image name** - the name of the resulting image.

* **Docker file path and its name** - this is optional and should only be used if there are more than one dockerfile in your material or if the dockerfile is in one of the materials folders.

### --Tag settings--

* **Username** - it will precede the image name. For example, if Username is username and Image name is testdocker, the image name will be: username/testdocker. If the registry is also set to registry.example.io, the image name will be: registry.example.io/username/testdocker. **This is not the username which will be used in the docker login command !**

* **Image tag 1, 2, 3** - the tag of the images which will be pushed. Like in the picture below, you can also include information about the pipeline. Image tag 2 and Image tag 3 are optional.

### --Login settings--

* **Username** - the username which will be used in the docker login command.

* **Password** - the password which will be used in the docker login command.

* **E-mail adress** - the e-mail adress which will be used in the docker login command.

* **Registry URL for login** - the registry on which you are logging in and pushing.

![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data1.JPG)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/docker_pipeline_plugin_data2.JPG)

Using the example data used in the screenshots above, it will result in the following docker commands:

**Build command**: 

If you specify a dockerfile name:

docker build --tag=registry.example.io/testdocker --file=path_to_the_dockerfile/Dockerfile2

If you do not specify a dockerfile name:

docker build -t registry.example.io/testdocker path_to_the_dockerfile (which is constructed automatically)

**Tag command**:

docker tag -f registry.example.io/testdocker registry.example.io/username/testdocker:${GO_PIPELINE_LABEL}.latest.dev 

(where ${GO_PIPELINE_LABEL} will be replaced with your pipeline label. You don't have to use it, it's optional.)

**Login command**:

docker login --username=username --password=password --email=username@company.com https://registry.example.io

**Push command**:

docker push registry.example.io/testdocker:${GO_PIPELINE_LABEL}.latest.dev

### The plugin cleans up everything, whether all the commands have been successfully executed or not (ALL THE IMAGES, not just the images built or tagged using the plugin) !