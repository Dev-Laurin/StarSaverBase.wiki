## How to get the sample code up and running in Visual Studio Enterprise 2019 16.4.2 (.NET) 
### Shortened Version
1. Download the Issuetrak sample code from their [website](https://helpcenter.issuetrak.com/home/2324-api-samples-overview). 
2. Open a new console project (.NET) in Visual Studio.
3. Add Program.cs and AssemblyInfo.cs to the project. 
4. Right click on Dependencies under the Solution Explorer and add the dll's from the sample code. 
5. Run the program to see if the sample runs. 
6. Change the configuration values (APIVersion, APIKey, BaseApiurl). To test, directly change them in Program.cs, then use a configuration file like appsettings.json and load in the values so they are not uploaded to a remote repository. 
7. Set runIteration to false inside the Execute() function and write your code there. 
### Verbose (With Images)
1. Download the Issuetrak sample code from their [website](https://helpcenter.issuetrak.com/home/2324-api-samples-overview). 
2. Open a new console project (.NET) in Visual Studio.

[[images/visual_studio_new_console_proj.png]]
(Image1: A new C# Console Project in Visual Studio)

3. Add Program.cs and AssemblyInfo.cs to the project and delete the pre-existing Program.cs that VS creates for you.

[[images/add_files_to_proj]]
(Image2: Add the sample files to the project.)

4. Right click on Dependencies under the Solution Explorer and add the dll's from the sample code.

[[images/right_click_dependencies]]
[[images/browse_api_dlls]]