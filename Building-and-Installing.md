# How to build

On Windows / Visual Studio 2015:
- git clone
- open hl.sln
- choose either Release / ReleaseVS2013 (requires VS2013 installed) - and either x32 or x64
- compile

On Linux:
- install dependencies (see [README](https://github.com/HaxeFoundation/hashlink/blob/master/README.md))
- `make all`
- `make install`

You can only use CMAKE

# How to install

On Windows 
- Download the latest build from [the official website](https://hashlink.haxe.org/) (or compile the code yourself)
- Extract it where you want (For example C:/HashLink) 
- Copy the location of the folder containing hl.exe and paste it in your Path ([tutorial](https://docs.alfresco.com/4.2/tasks/fot-addpath.html))
- Restart your computer