Overview of the VSTSClient.ProcessTemplate tools parameters.

## Start
Use parameter `-h` to show the help

## Configuration
There are three options to configure the necessary settings for the connection. 
The settings that are needed are: 
* VSTS url
* Personal Access Token for VSTS
* BasePath - the local folder where all templates will get saved

### 1. Configure in VSTSClient.ProcessTemplate.Config
Save the settings inside the config with these keys:
```
    <add key="Url" value="" />
    <add key="PAT" value="" />
    <add key="BasePath" value="" />
```

### 2. Pass in the parameters with every call
E.g. when you run the list command, add these parameters to the command:

|Param|Meaning|Example|
|---|---|---|
|-l|to indicate you want to list the processes available in VSTS||
|-url|Add the url to VSTS|-url=https://myurl.visualstudio.com/|
|-pat|Add your personal access token|-pat=xyz1234|
|-st|Add your base path to store the process template files|-st='C:\VSTSClient\'|

