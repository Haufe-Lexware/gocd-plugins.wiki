## Install plugin
* Download [gocd-nessus-scan-plugin](https://github.com/Haufe-Lexware/gocd-plugins/blob/master/bin/gocd-nessus-scan-plugin-1.0.0.jar)
* Copy it to Go.CD server plugin external folder (path to go-server/plugins/external)
* Restart go-server service

## Add and configure task in your pipeline
### Add the nessus scan task to your pipeline 
Select "Security Scan Nessus" from add task drop down list.
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_new.png)

### Configure your scan task
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_configure.png)

### Store your scan result 
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_artifact.png)

### Add a custom tab to directly display scan results
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_customtab.png)

### Console output
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_console.png)

### Scan result 
![](https://raw.githubusercontent.com/wiki/Haufe-Lexware/gocd-plugins/img/nessus_task_result.png)





