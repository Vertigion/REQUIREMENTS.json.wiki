A global, read-only `$global:REQUIREMENTS` variable is created for use in your scripts.

For example, this JSON:

```json
[
    {
        "Command": "pactester.exe",
        "Version": "1.3.1",
        "URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
        "URL_f": "$requirement.Version",
        "Path": "{0}\\github_release_cache\\pacparser-{1}-win32\\",
        "Path_f": "@($env:Temp , $requirement.Version)"
    },
    {
        "Command": "Invoke-Pester",
        "Version": "3.3.9",
        "URL": "https://github.com/pester/Pester/archive/{0}.zip",
        "URL_f": "$requirement.Version",
        "Path": "{0}\\Documents\\WindowsPowerShell\\Modules\\Pester-{1}\\Pester.psd1",
        "Path_f": "@($env:UserProfile , $requirement.Version)",
        "Import": "Import-Module $Path"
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