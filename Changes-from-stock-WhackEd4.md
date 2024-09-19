## Files changed from stock WhackEd4 1.2.4

\build-release-package.cmd
>Change "set build_path" from 3.8 to 3.7.<br/>
Change "python_interpreter" from -3 to -3.7.<br/>
"Inno Setup 5" to "Inno Setup 6"<br/>
Add "-REDSKULL" to 7-zip instructions.

\README.md<br/>
\whacked4.fbp
>Add " REDSKULL" to four different cases of "WhackEd4" (all but the first one).<br/>
Update AboutDialogBase.<br/>
Add support for the MBF21 "fast" state.<br/>
>Add MBF21 infighting/splash Thing properties.

\whacked4.iss
>Change `Source: .\build\exe.win32-3.8\*.*;` to `Source: .\build\exe.win32-3.7\*.*;`.<br/>
Add "REDSKULL" to "AppName", "AppVerName", "DefaultDirName", "DefaultGroupName" and "OutputBaseFilename".

\cfg\tables_*.json
>Add "fastState" MBF21 information.<br/>
Add MBF21 infighting/splash Thing properties.

\cfg\tables_doom19.json
>Add DEHEXTRA, Doom Legacy, and ZDaemon text strings.

\cfg\tables_doom19u.json
>Add DEHEXTRA, Doom Legacy, and ZDaemon text strings.

\cfg\tables_zdaemon.json
>Add DEHEXTRA information.<br/>
Fix "Rocket explosion style" not offering valid input options.

\res\logo.png<br/>
\src\whacked4\config.py
>Add " REDSKULL" to "APP_NAME = ".

\src\whacked4\dehacked\entries.py
>Add support for the MBF21 "fast" state.<br/>
>Add MBF21 infighting/splash Thing properties.

\src\whacked4\dehacked\patch.py
>Import from upstream a bug that mismatches whether or not to print "BETA" in patches.

\src\whacked4\doom\wad.py
>Add detection for chex.wad and chex3.wad IWADs.

\src\whacked4\ui\windows.py
>Rebuilt with wxFormBuilder v3.9.0.

\src\whacked4\ui\dialogs\stringdialog.py
>Remove non-extended DEH character limit.

\src\whacked4\ui\editors\statesframe.py
>Add support for the MBF21 "fast" state.<br/>
Change ◾ (or [u'\u25FE'](https://www.compart.com/en/unicode/U+25FE)) to proper [Unicode implementation](https://stackoverflow.com/questions/10569438/how-to-print-unicode-character-in-python).

\src\whacked4\ui\editors\thingsframe.py
>Change `windows.THING_VAL_RADIUS` and `windows.THING_VAL_HEIGHT` from `'fixed'` to `'int'`.<br/>
Change `/ self.FIXED_UNIT` to `// self.FIXED_UNIT`.<br/>
Add ` or key == 'radius' or key == 'height'` to `elif key == 'speed' and self.thing_is_projectile`.<br/>
Import commit [c13acd35](https://github.com/GitExl/WhackEd4/commit/c13acd357f394214d64f05368bbfc902e6fcfc6f) from upstream WhackEd4.<br/>
>Add MBF21 infighting/splash Thing properties.

## Files changed from stock WhackEd4 1.2.2(.5)

\build-release-package.cmd
>Change "app_version" from 1.2.2.<br/>
Change "set build_pat" and "set python_interpreter" from Python 3.7 to 2.7.<br/>
"Inno Setup 5" to "Inno Setup 6"<br/>
Add "-REDSKULL" to 7-zip instructions.

\README.md<br/>
\whacked4.fbp
>Add " REDSKULL" to four different cases of "WhackEd4" (all but the first one).<br/>
Update AboutDialogBase.<br/>
Add in [UI fix](https://github.com/GitExl/WhackEd4/commit/d15e62ef39084739ece16db22f8e0405c4c54938).<br/>
Add in [Thing](https://github.com/GitExl/WhackEd4/commit/8f86eaec905731bbeb3a8dfe1dfe5478df2fa98f) [display 2x](https://github.com/GitExl/WhackEd4/commit/69835678111ebcaed376b45a89535e5d13a72bc4).<br/>
Add support for the MBF21 "fast" state.<br/>
>Add MBF21 infighting/splash Thing properties.

\whacked4.iss
>Downgrade Python 3.7 to 2.7 in [Files].<br/>
Change all three version numbers from 1.2.2.<br/>
Add "REDSKULL" to "AppName", "AppVerName", "DefaultDirName", "DefaultGroupName" and "OutputBaseFilename".

\cfg\tables_*.json
>Add "fastState" MBF21 information.<br/>
Add MBF21 infighting/splash Thing properties.

\cfg\tables_doom19.json
>Add DEHEXTRA, Doom Legacy, and ZDaemon text strings.

\cfg\tables_doom19u.json
>Add DEHEXTRA, Doom Legacy, and ZDaemon text strings.

\cfg\tables_zdaemon.json
>Add DEHEXTRA information.<br/>
Fix "Rocket explosion style" not offering valid input options.

\res\logo.png<br/>
\src\whacked4\config.py
>Add " REDSKULL" to "APP_NAME = ".<br/>
Change "APP_VERSION" from 1.2.2.<br/>
Set "APP_BETA" to False.

\src\whacked4\settingshandler.py
>Add in [the blank](https://github.com/GitExl/WhackEd4/commit/21e0691df86c37eae57668121c705ec17f3de3d3) [settings.json fix](https://github.com/GitExl/WhackEd4/commit/ef0451cd2044aea2dab4f9d445febbe18738efeb).

\src\whacked4\dehacked\entries.py
>Add support for the MBF21 "fast" state.<br/>
>Add MBF21 infighting/splash Thing properties.

\src\whacked4\dehacked\patch.py
>Import from upstream a bug that mismatches whether or not to print "BETA" in patches.

\src\whacked4\doom\wad.py
>Add detection for chex.wad and chex3.wad IWADs.

\src\whacked4\ui\mainwindow.py
>Add in [this commit](https://github.com/GitExl/WhackEd4/commit/6ab9e0a0bf9037ae9509ec56299d2873cb1f314d) to address a crash when opening and selecting "Recent files".

\src\whacked4\ui\windows.py
>Rebuilt with wxFormBuilder v3.9.0.

\src\whacked4\ui\dialogs\stringdialog.py
>Remove non-extended DEH character limit.

\src\whacked4\ui\editors\statesframe.py
>Add in [UI fix](https://github.com/GitExl/WhackEd4/commit/d15e62ef39084739ece16db22f8e0405c4c54938).<br/>
Add in [Thing](https://github.com/GitExl/WhackEd4/commit/8f86eaec905731bbeb3a8dfe1dfe5478df2fa98f) [display 2x](https://github.com/GitExl/WhackEd4/commit/69835678111ebcaed376b45a89535e5d13a72bc4).<br/>
Add support for the MBF21 "fast" state.

\src\whacked4\ui\editors\thingsframe.py
>Add MBF21 infighting/splash Thing properties.

## Files changed from stock WhackEd4 1.2.0

\build-release-package.cmd
>"Inno Setup 5" to "Inno Setup 6"<br/>
Add "-REDSKULL" to 7-zip instructions.

\README.md
\whacked4.fbp
>Add " REDSKULL" to three different cases of "WhackEd4" (all but the first and last ones).<br/>
Update AboutDialogBase.

\whacked4.iss
>Add "-REDSKULL" to "OutputBaseFilename".

\cfg\tables_boom.json
>Change "REDSKUL" to "REDSKULL".

\cfg\tables_doomretro.json
>Change "REDSKUL" to "REDSKULL".

\cfg\tables_mbf.json
>Change "REDSKUL" to "REDSKULL".

\cfg\tables_zdaemon.json
>Change "REDSKUL" to "REDSKULL".

\src\whacked4\config.py
>Add " REDSKULL" to "APP_NAME = ".

\src\whacked4\ui\windows.py
>Rebuilt with wxFormBuilder v3.6.0.