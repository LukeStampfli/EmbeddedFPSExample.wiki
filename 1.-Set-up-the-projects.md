## Setup
- Create a repository or folder for the unity projects, name it something like EmbeddedFPSExample

## Setup the client
- Create a new Unity project (I called mine EmbeddedFPSClient).
- Head to the Asset Store and download the newest version of Darkrift 2.
- Create a basic folder structure (create a "Prefabs", "Scenes" and "Scripts" folder)
- In Build settings -> Player -> Other settings settings, make sure that Scripting Runtime Version is set to .Net 4.x equivalent.
- Create a Scene "Main" in the scenes folder

## Setup the server
Repeat the setup from the client but name the project something like EmbeddedFPSServer

## Creating a folder Junction to share scripts
```diff
- I usually use a shared .dll file in a seperate project and not folder junction. both are viable options
```
Some scripts will be used by the client and the server, having a way to synchronize them saves time. There are many good ways to do that. For the sake of simplicity we will use a folder junction. A folder junction synchronizes all files inside a folder to another folder. 
- Create a "shared" folder inside the Scripts folder of the client and the server project.

### Windows:
- open the cmd.exe
- type: ```mklink /J "Client shared folder" "server shared folder"```\
(Replace "Client/Server shared folder" with just the path, don't write the "")

### Mac OS X
- open the terminal
- type: ```ln -s "Client shared folder" "server shared folder"```\



This junction will share all changes that we make on the client **But not the other way around so we will edit scripts in the shared folders always in the clients folder.**

Now the setup is done and we can start to write some code :smiley: 