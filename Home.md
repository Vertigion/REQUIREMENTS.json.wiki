# REQUIREMENTS.json

This is a simple script that reads a REQUIREMENTS document from a REQUIREMENTS.json file and does the necessary installs.

# Usage

Just put the code from `requirements.ps1` at the top of your script and make a `REQUIREMENTS.json` file. Alternatively, you could pull the code directly from GitHub ...

## Pull from GitHub

```posh
Invoke-Expression (Invoke-WebRequest 'https://raw.githubusercontent.com/UNT-CAS-ITS/REQUIREMENTS.json/v1.2/requirements.ps1' -UseBasicParsing).Content
```

Like obnoxiously short versions of commands? I've got you covered!

```posh
iex (iwr 'https://goo.gl/YKshrq' -useb).Content
```

[Check the latest release for the latest URL.](https://github.com/UNT-CAS-ITS/REQUIREMENTS.json/releases/latest)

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