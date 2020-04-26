# Advanced Customization

In addition to adding/customizing Model specific parameter page files, it is possible to remove and replace the default files using the same technique as discussed in the [Customization](https://github.com/Hwurzburg/FrskyLuaGCS/wiki/6-Customization) page. The locations of these files is shown in the next section.

Be sure to run the _**luagcs_compiler.lua**_ script in the SCRIPTS/TOOLS directory after making changes.

## File/Directory Structure
|    |	applied to all frametypes |	applied to all models |	Horus path |	Taranis path |
--- | ---| ---| ---| ---|
***Global files:***<br>default_params.lua default_commands.lua</br> | yes | yes | <sub>/SCRIPTS/TOOLS/yaapu</sub>	| <sub>/SCRIPTS/TOOLS/yaapu</sub> |
***Frame specific tuning files:*** plane_tune.lua, copter_tune.lua, etc | no | yes | /SCRIPTS/TOOLS/yaapu | /SCRIPTS/TOOLS/yaapu
***Frame specific param/command files:*** plane_params_1.lua, copter_params_1.lua, etc | no | yes | /SCRIPTS/YAAPU/CFG | /MODELS/yaapu
***Model specific param/command files:*** modelname_params_x.lua, modelname_commands_x.lua | yes | no | /SCRIPTS/YAAPU/CFG | /MODELS/yaapu
***Yaapu GCS.lua*** |  |  | 		/SCRIPTS/TOOLS | /SCRIPTS/TOOLS
***luagcs_compiler.lua***	 |  |  | 		/SCRIPTS | /SCRIPTS