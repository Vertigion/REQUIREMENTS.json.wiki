Really, you just need to put the code from `requirements.ps1` at the top of your script and make a `REQUIREMENTS.json` file. It's a lot of code to add to what might be a simple script, so I prefer pulling the code directly from GitHub and archiving it.

The [global:REQUIREMENTS](global%3AREQUIREMENTS) also contains some good usage examples that I have in production.

# Execute `requirements.ps1` Script

In order for this to work, you need to execute the `requirements.ps1` at the top of your script; it should be one of the first lines. Alternatively, you can just paste all the contents from requirements.ps1 in the top of your script ... but that's just stupid. :smile: 

## Pull from GitHub Everytime

```posh
Invoke-Expression (Invoke-WebRequest 'https://raw.githubusercontent.com/UNT-CAS-ITS/REQUIREMENTS.json/v1.2/requirements.ps1' -UseBasicParsing).Content
```

Like obnoxiously short versions of commands? I've got you covered!

```posh
iex (iwr 'https://goo.gl/YKshrq' -useb).Content
```

[Check the latest release for the latest URL.](https://github.com/UNT-CAS-ITS/REQUIREMENTS.json/releases/latest)

## Pull from GitHub and Archive

This also shows use of `Unblock-File` because I've seen cases where the downloaded string won't execute because it's blocked; even with the execution policy set properly. I don't understand how the string can be blocked, but this gets around the issue.

```powershell
$requirements_version = 'v1.4-beta.2'
$url = "https://raw.githubusercontent.com/UNT-CAS-ITS/REQUIREMENTS.json/${requirements_version}/requirements.ps1"
$req_ps1 = "${env:Temp}\requirements_${requirements_version}.ps1"
if (-not (Test-Path $req_ps1)) {
    Invoke-WebRequest $url -OutFile $req_ps1 -UseBasicParsing
    Unblock-File $req_ps1
}
& $req_ps1
```

## Pull from GitHub and Cache for a Day

```posh
$ver = '1.2'
$req = "${env:Temp}\github_release_cache\REQUIREMENTS.json-${ver}\REQUIREMENTS.ps1"
$url = "https://raw.githubusercontent.com/UNT-CAS-ITS/REQUIREMENTS.json/v${ver}/requirements.ps1"
if ((-not (Test-Path $req)) -or ((Get-ChildItem $req).CreationTime -lt (Get-Date).AddDays(-1))) {
    New-Item -ItemType Directory -Path (Split-Path $req -Parent) -Force | Out-Null
    Invoke-WebRequest $url -OutFile $req -UseBasicParsing
}
Invoke-Expression (Get-Content $req | Out-String)
```

# REQUIREMENTS.json Examples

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

## Download Without Importing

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

## Download to `$env:Temp`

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

# Known Issues

## Expected Variables Cannot Contain Variables

This isn't really an issue as much as a result of functionality. Never place variables in any [expected keys](Keys). Use the [formatter keys](Keys) to inject variables.

**Good:**

```json
"Import": "Import-Module {0}",
"Import_f": "$Path"
```

**Bad:**

```json
"Import": "Import-Module $Path"
```

**Note:** even the following will *not* work because the `$env:Temp` variable will *not* be evaluated:

```json
"Version": "1.1.1",
"Path": "${env:Temp}\\github_release_cache\\Write-Log-{0}\\Write-Log.ps1",
"Path_f": "$requirement.Version"
```

The final path would be (notice the single quotes; paste it into powershell if you're confused):

```posh
'${env:Temp}\github_release_cache\Write-Log-1.1.1\Write-Log.ps1'
```