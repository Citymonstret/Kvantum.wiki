# Modules

The project is currently split into different interdependent modules.


| Module       | Description | Dependencies           | Link  |
| ------------- | --------------- |---------------| ------|
| Assert | Assertion utility | None | [link](https://github.com/IntellectualSites/IntellectualServer/tree/master/Assert) |
| Crush | Template engine | ServerAPI | [link](https://github.com/IntellectualSites/IntellectualServer/tree/master/Crush)|
| FileSystem | File system & management | None | [link](https://github.com/IntellectualSites/IntellectualServer/tree/master/FileSystem) |
| ServerAPI | Server API & Utility classes | Assert, FileSystem | [link](https://github.com/IntellectualSites/IntellectualServer/tree/master/ServerAPI) |
| IntellectualServer (main) | Server implementation | ServerAPI, Crush | [link](https://github.com/IntellectualSites/IntellectualServer) |