# **For Developers Only**

The goal of Scrummage is to be a framework in which users can develop plugins and contribute to in a communal fashion. It is evident that the list of plugins you can add to such a framework is endless. Scrummage attempts to narrow it down in a few ways, such as only picking one kind of plugin (i.e. The exploit search plugin - Vulners Search), while there are several exploit databases, Scrummage uses only one to perform it's OSINT searches.

If users of Scrummage are dissatisfied with the included plugins they should be able to fairly easily create a plugin for themselves to use as well as others in the community. Developers are free to develop plugins in their own forked repository and request to have it merged with the master branch. This request will be reviewed for it's functionality and security, as well as an assessment to ensure it leverages the framework appropriately, be approving it and adding it to the list of plugins.

## Breakdown of a Standard Plugin

Almost all plugins follow a standard procedure which performs the following:
1. Set a few global variables including the name of the Plugin and the name of the file extension you want to export the results to. E.g. .html:
```
Plugin_Name = "Rand_Plugin"
The_File_Extension = ".html"
```
2. Implement a Limit function which allows users to specify the number of results, this will be continued later on. This function is centralised in the General library. This step can be skipped if and only if you are sure that there will only be one result when the plugin is run for each query made. If this is the case you will also need to add the plugin name to the "Plugins_without_Limit" list towards the top of the main.py file.
```
Limit = General.Get_Limit(kwargs)
```
3. Recursively creates a directory structure to store results. Code example:
```
Directory = General.Make_Directory(Plugin_Name.lower())
```
4. Creates a log file and sets the logging level. Code example:  
```
logger = logging.getLogger()
logger.setLevel(logging.INFO)
Log_File = General.Logging(Directory, Plugin_Name.lower())
handler = logging.FileHandler(os.path.join(Directory, Log_File), "w")
handler.setLevel(logging.DEBUG)
formatter = logging.Formatter("%(levelname)s - %(message)s")
handler.setFormatter(formatter)
logger.addHandler(handler)
```
5. Attempts to import cache from previous runs. Code example:
```
Cached_Data = General.Get_Cache(Directory, Plugin_Name)
```
6. Converts the imported Query string, set by the web application into a list, if the string contains commas it will split the string into multiple list items split by either a comma followed by a space ", " or just a comma ",".
```
Query_List = General.Convert_to_List(Query_List)
```
7. At this point, you are ready to begin the fun. Depending on if your plugin uses an API or not, you may be required to add a Load_Configuration option to import the details from the config.json file. Please refer to other plugins for example. After developing the plugin there will be additional steps required if this is the case. Please configure this function exactly the same as other plugins. This will be reviewed and corrected if submitted incorrectly. From here use the details, if required, to perform the necessary search against the desired target, and from the result obtain a unique URL for the result, even if it means you have to craft it from something else, as well as a unique identifier such as a title. If the request is made via POST, it is acceptable to create a bogus URL to get around the unique link constraint; however, at the very least the bogus URL should contain the domain. Something such as: https://www.domain.com?UID.  
Please refer to other plugins regarding any confusion regarding the above.
8. If a Limit has been implemented Current_Step variables will need to be implemented to help count how many requests are being made; furthermore, a for loop should be used to iterate through results; furthermore, the for loop should verify whether the Current_Step is less than the Limit. If only one result is generated the for loop and limit parts can be omitted.
9. Each result link should be requested and the response stored in an output file using the requests library.
```
Response = requests.get(URL).text
```
10. The response should be outputted to a local file to create a local copy of the link. This function will return the output file, which will be used later on.
```
Output_file = General.Create_Query_Results_Output_File(Directory, Query, Plugin_Name, Response, ID, The_File_Extension)
```
11. If the Output_file is set, then the "General.Connections" class should be initialised and called as per below:
```
Output_Connections = General.Connections(Query, Plugin_Name, "domain.com", "Exploit Kind", Task_ID, Plugin_Name.lower())
Output_Connections.Output([Main_File, Output_file], URL, Title, Plugin_Name.lower())
```
Please use one of the exploit kinds from the approved list, that can be viewed in main.py.
12. Finally, if the Limit is implemented increase Current_Step by 1, also append the link to the Data_to_Cache list regardless of the limit.
```
Data_to_Cache.append(URL)
Current_Step += 1
```