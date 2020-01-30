## How to get the sample code up and running in Visual Studio Enterprise 2019 16.4.2 (.NET) 
### Shortened Version
1. Download the Issuetrak sample code from their [website](https://helpcenter.issuetrak.com/home/2324-api-samples-overview). 
2. Open a new console project (.NET) in Visual Studio.
3. Add Program.cs and UFII.cs to the project. 
4. Right click on Dependencies under the Solution Explorer and add the dll's from the sample code. 
5. Install System.Configuration from the NuGet Package Manager. 
6. Add a new App.config file to the project. 
7. Change the configuration values (APIVersion, APIKey, BaseApiurl) via the following format in App.config. 
 ```xml 
<appSettings>
    <add key="url" value="http://www.google.com"/>
    <add key="apiVersion" value="1"/>
    <add key="apiKey" value="somelongstringhere"/>
    <add key="username" value="UserName"/>  
</appSettings>
```
8. Installation complete. [Get Started using the API](https://github.com/Dev-Laurin/StarSaverBase/wiki/IssueTrak----Getting-Started)
### Verbose (With Images)
1. Download the Issuetrak sample code from their [website](https://helpcenter.issuetrak.com/home/2324-api-samples-overview). 
2. Open a new console project (.NET) in Visual Studio.

[[images/visual_studio_new_console_proj.png]]
(Image1: A new C# Console Project in Visual Studio)

3. Add Program.cs and AssemblyInfo.cs to the project and delete the pre-existing Program.cs that VS creates for you.

[[images/add_files_to_proj.png]]
(Image2: Add the sample files to the project.)

4. Right click on Dependencies under the Solution Explorer and add the dll's from the sample code.

[[images/right_click_dependencies.png]]
(Image3: Menu for adding references to dependencies list.)
[[images/browse_api_dlls.png]]
(Image4: Browsing for the API DLLs)

5. Install System.Configuration by going to Tools->NuGet Package Manager->Manage Packages. Under browse search for System.Configuration and install it into your project.

[[images/find_nuget_package_manager.png]]
(Image5: Tools menu expanded to find NuGet)
[[images/nuget_window.png]]
(Image6: Nuget Package Manager Window)

6. Add the App.config file to your project. Right click on your C# project and add a new file. Search for configuration. 

[[images/add_new_files.png]]
(Image7: Add new files to a project.)
[[images/find_app_config.png]]
(Image8: Add Application Configuration file.)

7. In the App.config file type your values for the API url, API Version, API Key, and any others in the following format. 
```xml 
<appSettings>
    <add key="url" value="http://www.google.com"/>
    <add key="apiVersion" value="1"/>
    <add key="apiKey" value="somelongstringhere"/>
    <add key="username" value="UserName"/>  
</appSettings>
```
8. Installation complete. [Get Started using the API](https://github.com/Dev-Laurin/StarSaverBase/wiki/IssueTrak----Getting-Started)