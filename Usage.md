# Usage

## Work from Local

```json
[
	{
		"Command": "Write-Log",
		"Version": "1.1.1",
		"URL": "https://github.com/UNT-CAS-ITS/Write-Log/archive/v{0}.zip",
		"URL_f": "$requirement.Version",
		"Path": ".\\Write-Log-{0}\\Write-Log.ps1",
		"Path_f": "$requirement.Version",
		"Import": "."
	}
]
```

## Download without importing

This is useful when pulling binary files or something else that won't work with the  import (`.`) command.

```json
[
	{
	        "Command": "{0}\\pactester.exe",
	        "Command_f": "$Path",
	        "Version": "1.3.1",
	        "URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
	        "URL_f": "$requirement.Version",
	        "Path": "{0}\\github_release_cache\\pacparser-{1}-win32\\",
	        "Path_f": "@($env:Temp , $requirement.Version)"
	}
]
```

## Download everything to `$env:Temp`.

```json
[
	{
		"Command": "Write-Log",
		"Version": "1.1.1",
		"URL": "https://github.com/UNT-CAS-ITS/Write-Log/archive/v{0}.zip",
		"URL_f": "$requirement.Version",
		"Path": "{0}\\github_release_cache\\Write-Log-{1}\\Write-Log.ps1",
		"Path_f": "@($env:Temp , $requirement.Version)"
	}
]
```

**Note:** the following will *not* work because the `$env:Temp` variable will *not* be evaluated:

```json
"Path": "${env:Temp}\\github_release_cache\\Write-Log-{0}\\Write-Log.ps1",
"Path_f": "$requirement.Version"
```

The final path would be (notice the single quotes; paste it into powershell if you're confused):

```posh
'${env:Temp}\github_release_cache\Write-Log-1.1.1\Write-Log.ps1'
```
