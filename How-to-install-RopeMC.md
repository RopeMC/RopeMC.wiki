**Warning: Until now the installation has to be done manually. This installation guide will only be valid until the installer is finished.**

* Download the latest version of RopeMC from the releases tab.

## Windows
Open your .minecraft folder, located in Roaming. This folder can be opened through two methods explained here:
```
Windows Menu -> Search for "Run a command" -> Prompt %appdata% -> Enter -> Windows Explorer appears -> .minecraft
```
```
Press Windows + R -> Prompt %appdata% -> Enter -> Windows Explorer appears -> .minecraft
```
Place your downloaded .jar file into the .minecraft-directory and rename it to RopeMC.jar

## macOS
Your minecraft folder is located under:
```
*Volume*/Users/*User*/Library/Application Support/minecraft
```
*Notice: please replace "User" and "Volume" with your device name and your username.*
The folder is located under the Library-Subdirectory, which is not accessible at default/invisible at default. How to access it is explained [here!](http://macminecraft.com/minecraft-folder-on-a-mac/)
## GNU/Linux
Open your .minecraft-folder, which is located under $HOME/.minecraft. Your .minecraft-directory may be hidden at default too, because it is a dotfile-directory. You can toggle the visibility through "View -> Show hidden files" or Ctrl+H, which should work on every File Manager in the Linux subsystem.

* Open your Minecraft Launcher and create a new profile or choose an existing one. Please check the version list for which Minecraft versions currently work in the moment. The best results can be accomplished with *v1.8.8.*

Enable your Advanced Settings, tick/toogle the JVM-Arguments box and add the following to the end of the line:
```
-javaagent:RopeMC.jar
```
Save your changes and start Minecraft. You should be ready to go!

## Troubleshooting
### "My Minecraft crashes directly after I started it!"
* Make sure you are using the latest release version of RopeMC.
* Check if you named the jar properly and your JVM-Argument uses the right syntax/is written correctly.
* Are you using one of the supported Minecraft versions?