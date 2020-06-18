# Auto-Exporting

Starting in v1.0.0, OpenSCAD for VS Code has the ability to automatically name files when exporting. This can be customized in the `openscad.export.autoNamingFormat` configuration. 

By default, auto-naming is disabled, but can be enabled through the configurations:
- `openscad.export.useAutoNamingExport` - When enabled, the standard action of **Export Model** will automatically choose a name based on the configuration `openscad.export.autoNamingFormat` and export without a save dialogue.
Note that when this option is enabled, the save dialogue can still be opened by `alt + clicking` the **Export Model** button. Also, the save dialogue can always be accessed by running **Export Model with Save Dialogue** through the command palette.
- `openscad.export.useAutoNamingInSaveDialogues` - The default name of to-be exported files in save dialouges will be generated according to the config of `openscad.export.autoNamingFormat` instead of using the original filename.

Auto Naming uses a list of predefined variables, mostly based on those used in VS Code's `tasks.json` file. Note: a full list of those variables can be found here: <https://code.visualstudio.com/docs/editor/variables-reference>

## Reference Variables

A full list of supported variables used for auto exporting can be found below. Note that the "current open file" refers to whichever file is being exported. This file may not be open if an export is initiated through a context menu.

- **${workspaceFolder}** - The path of the folder open in VS Code
- **${workspaceFolderBasename}** - The name of the folder opened in VS Code without any slashes(/)
- **${file}** - Full path of the current opened file
- **${relativeFile}** - The path of the currently open file relative to `workspaceFolder`
- **${relativeFileDirname}** - The current opened file's dirname relative to `workspaceFolder`
- **${fileBasename}** - The current opened file's basename
- **${fileBasenameNoExtension}** - The current opened file's basename with no file extension
- **${fileDirname}** - The current opened file's dirname
- **${fileExtname}** - The current opened file's extension. This will (probably) always be `.scad`
- **${exportExtension}** - The file extension used in the export. E.g. `stl`, `png`, etc. **Note:** Does not include the `.`
- **${#}** - Auto versioning placeholder. Starts at '1' and increments each time you export a file, keeping old versions and preventing accidental overrides.

## Default Format

The default export format is: `${fileBasenameNoExtension}.${exportExtension}`

However, you may also like: `${fileBasenameNoExtension}_${#}.${exportExtension}` or `Exports/${fileBasenameNoExtension}_${#}.${exportExtension}`

## Auto-Versioning

The auto-versioning placeholder, `${#}` can be used to keep track of versions and prevent accidental overrides of exported files. When exporting using the auto-versioning placeholder, the extension will first scan all the files in the directory where the file will be exported to. Then, it will replace `${#}` with the next largest available number as to not conflict with the file name or extension.

### Auto-Versioning Example# 

Suppose that you export the file; `myModel.scad`, using the export format: `${fileBasenameNoExtension}_${#}.${exportExtension}`

The first time `myModel.scad` is exported to a `stl` file, it would be named: `myModel_1.stl`. The next time the model is exported, it would be named `myModel_2.stl`, and so on.

## Planned Features

Here's a list of planned features for exporting files. There's no set time for when these will be implemented as features.

- Configuration for a unique export format on a per-file extension basis
- Add line to be detected in `.scad` files to use as preferred export format
- Add support for **${var:VAR_NAME}** variable to include local variables in file name
- Add method to include current date/time in exports
