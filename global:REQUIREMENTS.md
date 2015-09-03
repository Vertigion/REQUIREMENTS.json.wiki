A global, read-only `$global:REQUIREMENTS` variable is created for use in your scripts.

For example, this JSON:

```json
[
    {
        "Command": "Get-FolderItem",
        "Version": "2014.01.16",
        "Source": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7",
        "URL": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7/file/107404/1/Get-FolderItem.ps1",
        "Path": "{0}\\github_release_cache\\Get-FolderItem-{1}\\Get-FolderItem.ps1",
        "Path_f": "@($env:Temp , $requirement.Version)",
        "Import": "."
    }
]
```

Will create this `$global:REQUIREMENTS` object:

```powershell
Command : Get-FolderItem
Version : 2014.01.16
Source  : https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7
URL     : https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7/file/107404/1/Get-FolderItem.ps1
Path    : C:\Users\VertigoRay\AppData\Local\Temp\github_release_cache\Get-FolderItem-2014.01.16\Get-FolderItem.ps1
Import  : .
```