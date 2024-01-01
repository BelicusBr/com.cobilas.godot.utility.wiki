The `GDDirectory` class obtains all or part of the directories present in the game.

| Properties | Description |
|---|---|
| string GDFileBase.Path | Gets the full path of the file or directory. |
| string GDFileBase.Name | Gets the name of the file or directory. |
| int GDDirectory.Count | Gets the subdirectory number. |
| GDFileBase GDFileBase.Parent | Gets the parent directory. |
| GDFileAttributes GDFileBase.Attribute | Gets the attribute of the file or directory. |
| string GDFileBase.NameWithoutExtension | Gets the name without the file extension. |

| Methods | Description |
|---|---|
| GDDirectory GDDirectory.[GetGDDirectory()](#getgddirectory) | Gets the <kbd>res://</kbd> directory. The <kbd>res://</kbd> directory is the game's root directory. |
| GDDirectory GDDirectory.GetGDDirectory(string) | Gets the specified directory.(example: <kbd>res://folder</kbd>, <kbd>user://folder</kbd>, <kbd>C://temp/folder</kbd>) |
| GDFile GDDirectory.GetFile(string, bool:false) | Gets a specific file in the directory. |
| GDFile[] GDDirectory.GetFiles(bool:false) | Gets all files in the directory. |
| GDDirectory[] GDDirectory.GetDirectories() | Gets all subdirectories of the directory. |
| bool GDDirectory.RemoveFile(string) | Removes the specified file from the directory. |
| bool GDDirectory.RemoveDirectory(string) | Removes the specified subdirectory in the directory. |
| GDDirectory GDDirectory.GetDirectory(string, bool:false) | Gets all subdirectories specified in the directory. |

### GetGDDirectory()
dahfjhdajjskcvakdhvfhdsiufhsdhushgihsdfhuahufhbsxhc