A global, read-only variable is created for use in your scripts. The variable, `$global:REQUIREMENTS`, was created for two reasons: debugging and usage in your scripts. What do I mean? Maybe it's easier to just show you ...

For example, this JSON:

```json
[
    {
        "Name": "pacparser",
        "Command": "pactester.exe",
        "Version": "1.3.1",
        "URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
        "URL_f": "$requirement.Version",
        "Path": "{0}\\REQUIREMENTS.json\\pacparser-{1}-win32\\",
        "Path_f": "@($env:Temp , $requirement.Version)"
    },
    {
        "Name": "Pester",
        "Command": "Invoke-Pester",
        "Version": "3.3.9",
        "URL": "https://github.com/pester/Pester/archive/{0}.zip",
        "URL_f": "$requirement.Version",
        "Path": "{0}\\Documents\\WindowsPowerShell\\Modules\\Pester-{1}\\Pester.psd1",
        "Path_f": "@($env:UserProfile , $requirement.Version)",
        "Import": "Import-Module {0}",
        "Import_f": "$Path"
    },
    {
        "Name": "Get-FolderItem",
        "Command": "Get-FolderItem",
        "Version": "2014.01.16",
        "Source": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7",
        "URL": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7/file/107404/1/Get-FolderItem.ps1",
        "Path": "{0}\\REQUIREMENTS.json\\Get-FolderItem-{1}\\Get-FolderItem.ps1",
        "Path_f": "@($env:Temp , $requirement.Version)",
        "Import": "."
    }
]
```

Will create this `$global:REQUIREMENTS` object:

```powershell
Name        : pacparser
Command     : pactester.exe
Version     : 1.3.1
URL         : https://github.com/pacparser/pacparser/releases/download/1.3.1/pacparser-1.3.1-win32.zip
Path        : C:\Users\VertigoRay\AppData\Local\Temp\REQUIREMENTS.json\pacparser-1.3.1-win32\
PathCommand : C:\Users\VertigoRay\AppData\Local\Temp\REQUIREMENTS.json\pacparser-1.3.1-win32\pactester.exe

Name        : Pester
Command     : Invoke-Pester
Version     : 3.3.9
URL         : https://github.com/pester/Pester/archive/3.3.9.zip
Path        : C:\Users\VertigoRay\Documents\WindowsPowerShell\Modules\Pester-3.3.9\Pester.psd1
Import      : Import-Module C:\Users\VertigoRay\Documents\WindowsPowerShell\Modules\Pester-3.3.9\Pester.psd1

Name        : Get-FolderItem
Command     : Get-FolderItem
Version     : 2014.01.16
Source      : https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7
URL         : https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7/file/107404/1/Get-FolderItem.ps1
Path        : C:\Users\VertigoRay\AppData\Local\Temp\REQUIREMENTS.json\Get-FolderItem-2014.01.16\Get-FolderItem.ps1
Import      : .
```

This is especially useful when requiring a binary file. For example, after my `REQUIREMENTS.json` invocation, I use this to set the `.exe` to a variable:

```powershell
$pactester = ($global:REQUIREMENTS | ?{ $_.Name -eq 'pacparser' }).PathCommand
```

Then I use this to run the `.exe`:

```powershell
& $pactester -p $pac.Name -u $url
```

# Cannot overwrite variable REQUIREMENTS

While debugging, you may run into this error message: `SessionStateUnauthorizedAccessException: Cannot overwrite variable REQUIREMENTS because it is read-only or constant.`

You will need to removed the variable before you can re-test. When removing the variable, you will need to use `-Force` as shown:

```powershell
Remove-Variable -Scope global -Name REQUIREMENTS -Force
```