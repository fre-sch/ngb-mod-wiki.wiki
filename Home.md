* Main content file is: 
  `%steamlibrary%\steamapps\common\BGMC\NewGundamBreaker\Content\Paks\pakchunk0-WindowsNoEditor.pak`
* Can be opened and content extracted using [UE Viewer](https://www.gildor.org/en/projects/umodel)
* Can also be opened and content extracted using UE4.16 Unrealpak.
* [UAssetEditor](https://github.com/kaiheilos/Utilities) works for opening, editing and saving most UAsset files
* Game loads additional PAK-files in `%steamlibrary%\steamapps\common\BGMC\NewGundamBreaker\Content\Paks` if EAC is disabled
* EAC can be disabled by creating 
  `%steamlibrary%\steamapps\common\BGMC\NewGundamBreaker\Binaries\Win64\steam_appid.txt` with content `738530`.
  Then do not start game from within steam, instead start using `%steamlibrary%\steamapps\common\BGMC\NewGundamBreaker\Binaries\Win64\NewGundamBreaker.exe`

## PAK file

* Creating PAKs must be done using `UE_4.16\Engine\Binaries\Win64\Unrealpak.exe`, newer versions of UnrealPak create unloadable PAK files. Unreal 4.16 can be installed from Epic Store for free.
* Must have mount point `../../../`
* Must have directory structure:
```
NewGundamBreaker/
  Content/
    ... modded files
```

## Other Game Files

* [[LevelUpTable.uasset]]
* [[Mission.uasset]]
* [[MissionTable.uasset]]