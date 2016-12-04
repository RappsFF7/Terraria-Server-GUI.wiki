Terraria-Server-GUI is a graphical user interface to the [Terraria](http://wiki.terrariaonline.com/Terraria_Wiki) video game dedicated server. It doubles as a command line interpreter when running the server so you do not lose any functionality the server may have. The application is coded in [C#](http://en.wikipedia.org/wiki/C_Sharp_%28programming_language%29) under the [.NET Framework](http://en.wikipedia.org/wiki/.NET_Framework) 4 (which is the same language official Terraria dedicated server is written in).

### Run as a Service
This isn't provided natively in TSG (yet?), but can be easily done using a free service wrapper (I use [NSSM](https://nssm.cc/download)) with the "-start" argument in TSG. Note, since TSG requires a GUI/desktop interface you can't run as a "local system account" (the default for any windows service) and must configure an actual user to run the service. Also, you don't have access to the GUI (and server command line) using NSSM, but TSG will save the world when stopped, and the backup will run if specified.

### Screenshots
![TSG-Alpha-1.5-StartCommand](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_15_CommandLineStartup.png) 
<br>TSG tabs with steam, expert mode, and other options now available

![TSG-Alpha-1.4-SteamOptions](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_14_SteamOptions.png) 
<br>TSG main tabs with steam + other new options (UI didn't change, screenshots are now in Windows 10)

![TSG-Alpha-1.4-ExpertMode](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_14_ExpertMode.png)  <br>TSG creation tabs with expert mode (UI didn't change, screenshots are now in Windows 10)

![TSG-Alpha-1.2-Main-Running](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_12_main_running.png)  
TSG main tab while running the server  
  
![TSG-Alpha-1.2-Auto-Creation-and-Debug](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_12_auto-creation_w_debug-open.png)  
TSG auto creation tab with the debug menu open (debug added in alpha 1.2)
  
![TSG-Alpha-1.2-Backup](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_12_backup.png)  
TSG autosave options (added in alpha 1.1)  
  
![TSG-Alpha-1.2-Logging](http://i828.photobucket.com/albums/zz207/RappsFF7/TerrariaServerGUI/TSG_12_logging.png)  
TSG logging option (partially added in alpha 1.2)  