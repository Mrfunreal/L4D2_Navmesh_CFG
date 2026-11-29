### L4D2 Navmesh Edit CFG set
This set of CFG files will make navmesh editing in L4D2 easier.
It contains pre-bound commands for selecting, editing, drawing lowering/raising and otherwise altering navmesh. As well as a file to toggle Population editing and assigning places easier.

Check ``!Navmesh`` and ``!NavPopulationEditToggle`` to see the accumulated commands and their assigned keybinds.<br>
Each command has an explanation on what it does. You can also change the keybinds if you want.

⚠️ **Warning:**<br>
    !Navmesh.cfg writes a config file based on your current settings in order to not overwrite your keybinds.<br>
    But this includes all settings, including resolution, sound volume, Field-Of-View, ect.<br>
    If you change your settings, you should run ``host_writeconfig !navundo_defaultbinds.cfg`` to stop Navmesh mode from reverting settings.

<a href="https://ko-fi.com/A0A11XXM4Q">  <img src="https://raw.githubusercontent.com/Mrfunreal/Various/refs/heads/main/images/Ko-Fi_smaller.png" width="50%"></a><br>
 
### Install Instructions
<details>
<summary>Click me to expand instructions</summary>

1. Download and unpack this repo via "Code > Download Zip" into ```steamapps\common\Left 4 Dead 2\left4dead2\cfg```. 
2. Make sure to rename the folder to ```L4D2_Navmesh_CFG```, removing the "-Main".
3. Create an autoexec file file called ```!exec.cfg``` in ```steamapps\common\Left 4 Dead 2\left4dead2\cfg``` containing the following:<br>
```
bind home "exec L4D2_Navmesh_CFG/!NavPopulationEditToggle"  //Bind Home to population edit mode.
bind pgup "exec L4D2_Navmesh_CFG/!Navmesh"                  //Bind PageUp to enable navmesh mode.
bind pgdn "exec L4D2_Navmesh_CFG/!Navmesh_undo"             //Bind PageDown to disable navmesh mode.
echo "Write new config using: host_writeconfig 	!navundo_defaultbinds.cfg"
```
You can edit the keybinds if you want.
   
4. add ```exec !exec.cfg``` to your launch options.
<img src="pictures/exec.jpg"/>
  
5. When in a map, press PageUp to enter NavEdit mode. Unless you changed keybinds.
</details>

