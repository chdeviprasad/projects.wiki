# Porting a C++ MMORPG  game to Browser



#### Requirements

An MMORPG game,  currently working in windows PC platform, needs to be ported to web platform enabling users to play from all major browsers  and operating systems such as Chrome, firefox, safari, Edge  on Windows, Linux and MacOS



#####  Current System Details

1. Implemented in  C++, with  MSSQL (SQL Server) as database (via ODBC)
2. Optimised to support tens of thousands of users.


![Current System](https://github.com/chdeviprasad/projects/blob/main/resources/image-20210106141917301.png)




##### Goals for Porting

1. A new web browser based GUI, implemented using *standard web technologies* such as HTML, Javascript, CSS etc 
2. The new UI should support all major browsers, without any need for plugins
3. Load time. speed and concurrency should be same as   current system.
4. All features should work as in current system, without bugs or errors


![Ported System](https://github.com/chdeviprasad/projects/blob/main/resources/image-20210106140006925.png)

##### High Level Steps of Porting 

1. Identify the code in C++ which handles UI (Graphics and UI generation, capturing user keyboard and mouse events)
2. Port the current C++ UI component to  web UI (HTML/Javascript) 
3. Implement a new web API to interact with web UI
4. Install a new web server and configure it to work with the new web api.



##### Implementation Choices that needs to be made

1. Which browser UI technologies to use for game graphics ?  SVG or HTML canvas  or WebGL
2. Which webserver to use ?  Apache, IIS or any other
3. Which language/framework to use for building new WebAPI ? C++, python or NodeJS

