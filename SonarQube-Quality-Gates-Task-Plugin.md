## Install plugin
* Download [gocd-sonarqube-qualitygates-plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-sonar-qualitygates-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart go-server service.

## Define a quality gate in SonarQube
A SonarQube scan has to be already configured for your project. You can use sonar-runner or maven, gradle, msbuild plugins provided by SonarQube for scanning your project. See [analyzing source code](http://docs.sonarqube.org/display/SONAR/Analyzing+Source+Code) in SonarQube documentation for details.

### Connect a quality gate with your project
On your SonarQube server go to "Quality Gates" and add your project to a Quality Gate. You can use the predefined "SonarQube way" quality gate or you can define your own rules.
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/sonarqube_qualitygate_configure.png)

### Test your quality gate
After configuring a quality gate for your project run a SonarQube scan on your project. After completion, you will see a quality gate result on the dashboard of your project. (see red box on the screen)
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/sonarqube_qualitygate_result.PNG)

## Add and configure a task in your pipeline
### Add the SonarQube Quality Gates task to your pipeline 
Select "SonarQube - Quality Gate" from add task drop down list.
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/sonarqube_task_new.PNG)

### Configure your task
Enter the project key of your SonarQube project in the task configuration. Your SonarQube project key is displayed at the bottom of your SonarQube project dashboard.
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/sonarqube_find_project_key.PNG)

Select if the task will fail on a quality gate warning or error. If there is no quality gate defined for your project, the task will also fail and stop your pipeline. 
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/sonarqube_task_configure.png)

### Store your scan result 
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_artifact.png)

### Add a custom tab to directly display scan results
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_customtab.png)

### Console output
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_console.png)

### Scan result 
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_result.png)


