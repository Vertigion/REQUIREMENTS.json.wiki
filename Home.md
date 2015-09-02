This is a simple script that reads a REQUIREMENTS document from a REQUIREMENTS.json file and does the necessary installs.

**Why not just just [PsGet](http://psget.net)?** There's nothing wrong with [PsGet](http://psget.net), for modules. However, I wanted something that:

* Is simple to implement per script.
  * PsGet is very simple to implement; like REQUIREMENTS.json.
* Handled more than just Modules; such as ps1 files, exe files, dll files, etc.
  * PsGet is limited to modules.
* I didn't want to manage a directory listing of available modules.
* Could easily see and manage requirements in a separate file, like Python's [REQUIREMENTS.txt](https://pip.readthedocs.org/en/1.1/requirements.html).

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