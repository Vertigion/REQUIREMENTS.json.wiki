Really, you just need to put the code from `requirements.ps1` at the top of your script and make a `REQUIREMENTS.json` file. It's a lot of code to add to what might be a simple script, so I prefer pulling the code directly from GitHub and archiving it.

The [global:REQUIREMENTS](global%3AREQUIREMENTS) also contains some good usage examples that I have in production.

# Execute `requirements.ps1` Script

In order for this to work, you need to execute the `requirements.ps1` at the top of your script; it should be one of the first lines. Alternatively, you can just paste all the contents from `requirements.ps1` in the top of your script ... but that's just stupid. :smile: 

## Pull from GitHub Everytime

```posh
Invoke-Expression (Invoke-WebRequest 'https://raw.githubusercontent.com/Vertigion/REQUIREMENTS.json/v1.5.3/requirements.ps1' -UseBasicParsing).Content
```

Like obnoxiously short versions of commands? I've got you covered!

```posh
iex (iwr 'https://goo.gl/2QsYw7' -useb).Content
```

[Check the releases for the latest pre-release URL.](https://github.com/Vertigion/REQUIREMENTS.json/releases)

## Pull from GitHub and Archive

This also shows use of `Unblock-File` because I've seen cases where the downloaded string won't execute because it's blocked; even with the execution policy set properly. I don't understand how the string can be blocked, but this gets around the issue.

```powershell
$REQUIREMENTS_JSON = @{
    'version' = 'v1.5.3';
    'url' = 'https://raw.githubusercontent.com/Vertigion/REQUIREMENTS.json/{0}/requirements.ps1';
    'path' = "${env:Temp}\REQUIREMENTS.json\requirements_{0}.ps1"
}
if (-not (Test-Path ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version))) {
    New-Item -ItemType Directory -Path (Split-Path $REQUIREMENTS_JSON.path -Parent) -Force | Out-Null
    Invoke-WebRequest ($REQUIREMENTS_JSON.url -f $REQUIREMENTS_JSON.version) -OutFile ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) -UseBasicParsing
    Unblock-File ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version)
}
Invoke-Expression (Get-Content ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) | Out-String)
```

***Note:*** *If you take this code, don't forget to update the version key from v1.5.3 to the [latest version](/Vertigion/REQUIREMENTS.json/releases/latest).*

## Pull from GitHub and Cache for a Day

```posh
$REQUIREMENTS_JSON = @{
    'version' = 'v1.5.3';
    'url' = 'https://raw.githubusercontent.com/Vertigion/REQUIREMENTS.json/{0}/requirements.ps1';
    'path' = "${env:Temp}\REQUIREMENTS.json\requirements_{0}.ps1"
}
if (
    (-not (Test-Path ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version))) -or 
    ((Get-ChildItem ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version)).CreationTime -lt (Get-Date).AddDays(-1))
) {
    New-Item -ItemType Directory -Path (Split-Path $REQUIREMENTS_JSON.path -Parent) -Force | Out-Null
    Invoke-WebRequest ($REQUIREMENTS_JSON.url -f $REQUIREMENTS_JSON.version) -OutFile ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) -UseBasicParsing
    Unblock-File ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version)
}
Invoke-Expression (Get-Content ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) | Out-String)
```

***Note:*** *If you take this code, don't forget to update the version key from v1.5.3 to the [latest version](/Vertigion/REQUIREMENTS.json/releases/latest).*

## How I Use with Jenkins

When using this in [Jenkins](https://jenkins-ci.org), I like to break out the download of the into a separate *Build Step*. This *Build Step* downloads the file so my [Jenkins](https://jenkins-ci.org) server isn't downloading the `requirements.ps1` from GitHub over and over. I have several hourly jobs that utilize this method.

I create a *Windows PowerShell* Build Step as shown:

```powershell
$REQUIREMENTS_JSON = @{
    'version' = 'v1.5.3';
    'url' = 'https://raw.githubusercontent.com/Vertigion/REQUIREMENTS.json/{0}/requirements.ps1';
    'path' = "${env:Temp}\REQUIREMENTS.json\requirements_{0}.ps1"
}
if (-not (Test-Path ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version))) {
    New-Item -ItemType Directory -Path (Split-Path $REQUIREMENTS_JSON.path -Parent) -Force | Out-Null
    Invoke-WebRequest ($REQUIREMENTS_JSON.url -f $REQUIREMENTS_JSON.version) -OutFile ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) -UseBasicParsing
    Unblock-File ($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version)
}
($REQUIREMENTS_JSON.path -f $REQUIREMENTS_JSON.version) | Export-Clixml 'REQUIREMENTS_PS1'
```

***Note:*** *If you take this code, don't forget to update the version key from v1.5.3 to the [latest version](/Vertigion/REQUIREMENTS.json/releases/latest).*

The last line of the previous step stores the path to a file so it can be picked up by the next *Build Step*. Unfortunately, the environment variables won't carry to the next *Build Step* without help. You might be able to use [EnvInject Plugin](https://wiki.jenkins-ci.org/display/JENKINS/EnvInject+Plugin), but my way works fine for me without using another plugin.

On the following *Build Step*, where you can execute `requirements.ps1` script like this::

```powershell
Invoke-Expression (Get-Content (Import-Clixml 'REQUIREMENTS_PS1') | Out-String)
```

# REQUIREMENTS.json Examples

The `REQUIREMENTS.json` file will be looked for in the Script's directory and the current working directory. Additionally, the `REQUIREMENTS.json` file will be looked for with the Script's BaseName appended to the front; with an underscore (`_`) as a separator. This allows multiple scripts in the same directory to exist with different `REQUIREMENTS.json` files.  Here's an excerpt from the code that might help you understand:

```powershell
$MyInvocationPathParent = if ($MyInvocation.MyCommand.Path) { Split-Path $MyInvocation.MyCommand.Path -Parent } else { Get-Location }
$MyInvocationPathLeafBaseName = if ($MyInvocation.MyCommand.Path) { ([io.fileinfo](Split-Path $MyInvocation.MyCommand.Path -Leaf)).BaseName } else { $null }

$REQUIREMENTS_json_locations = @(
    "${MyInvocationPathParent}\${MyInvocationPathLeafBaseName}_REQUIREMENTS.json",
    "$(Get-Location)\${MyInvocationPathLeafBaseName}_REQUIREMENTS.json",
    "${MyInvocationPathParent}\REQUIREMENTS.json",
    "$(Get-Location)\REQUIREMENTS.json"
)
```

Okay ... I'll try to explain it without all the code:

- Assuming your current working directory is `C:\Temp`, but your Script is being called from `C:\Scripts\thing.ps1`.
- The `REQUIREMENTS.json` file will be looked for in the following locations, in this order:
  1. `C:\Scripts\thing_REQUIREMENTS.json`
  1. `C:\Temp\thing_REQUIREMENTS.json`
  1. `C:\Scripts\REQUIREMENTS.json`
  1. `C:\Temp\REQUIREMENTS.json`

## Work from Local

```json
[
    {
        "Command": "Write-Log",
        "Version": "1.1.1",
        "URL": "https://github.com/UNT-CAS-ITS/Write-Log/archive/v{0}.zip",
        "URL_f": "$requirement.Version",
        "Path": ".\\Write-Log-{0}\\",
        "Path_f": "$requirement.Version",
        "Import": ". {0}Write-Log-{1}\\Write-Log.ps1",
        "Import_f": "@($Path , $requirement.Version)"
    }
]
```

## Download Without Importing

This is useful when pulling binary files or something else that doesn't need to be imported (`.`/`Import-Module`).

```json
[
	{
	        "Command": "{0}\\pactester.exe",
	        "Command_f": "$Path",
	        "Version": "1.3.1",
	        "URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
	        "URL_f": "$requirement.Version",
	        "Path": "{0}\\REQUIREMENTS.json\\pacparser-{1}-win32\\",
	        "Path_f": "@($env:Temp , $requirement.Version)"
	}
]
```

## Download to `$env:Temp`

This is my preferred way of doing things. 

```json
[
    {
        "Command": "Write-Log",
        "Version": "1.1.1",
        "URL": "https://github.com/UNT-CAS-ITS/Write-Log/archive/v{0}.zip",
        "URL_f": "$requirement.Version",
        "Path": "{0}\\REQUIREMENTS.json\\Write-Log-{1}\\",
        "Path_f": "@($env:Temp , $requirement.Version)",
        "Import": ". {0}Write-Log-{1}\\Write-Log.ps1",
        "Import_f": "@($Path , $requirement.Version)"
    }
]
```

## Download from GitLab using a Private Token

[GitLab](https://gitlab.com) uses [Private Tokens](https://gitlab.com/help/api/README.md#introduction) to allow authentication via scripts. In order to use the method as shown, you will need to find a way to store [your Private Token](https://gitlab.com/profile/account) in a secure way. On my [Jenkins server](https://jenkins-ci.org), I've [set an environment variable](http://stackoverflow.com/a/19547770/615422) (`$env:GitPrivateToken`) that is a secure string converted to a string for storage:

```powershell
PS C:\> $env:GitPrivateToken = "QVy1PB7sTxfy4pqfZM1U" | ConvertTo-SecureString -AsPlainText -Force | ConvertFrom-SecureString
PS C:\> $env:GitPrivateToken
01000000d08c9ddf0115d1118c7a00c04fc297eb0000000009380a4882bd2e4aa84558b0eb0768d40000000002000000000003660000c000000010000000982605d41c71805326326357f52e44d90000000004800000a00000001000000063f5f17604f4f897a1f53012c023864630000000b8f769bf41d32ac0b5f495db3904ea9d78ee8e668587bd398c342d6fc00fda80d4a9508dc61a96601bc18c713a27bbf114000000140195bae5c767de634decdd92131ecee4bf8ef9
```

*No, that's not my Private Token ... [I used the example one](https://gitlab.com/help/api/README.md#introduction). Also, that's the string that I set in Global Properties.*  Then I just need to decode this secure string so I can pass it to my URL:

```powershell
PS C:\> $SecureString = ConvertTo-SecureString $env:GitPrivateToken
PS C:\> $BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($SecureString)
PS C:\> [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)
QVy1PB7sTxfy4pqfZM1U
```

Now that I've explained that, here's an example REQUIREMENTS.json entry that decodes `$env:GitPrivateToken`:

```json
[
    {
        "Command": "Invoke-GpoRdpAllow",
        "Version": "2015.09.22",
        "URL": "https://gitlab.com/posh/Invoke-GpoRdpAllow/repository/archive.zip?ref={0}&private_token={1}",
        "URL_f": "@($requirement.Version, [System.Runtime.InteropServices.Marshal]::PtrToStringAuto([System.Runtime.InteropServices.Marshal]::SecureStringToBSTR((ConvertTo-SecureString $env:GitPrivateToken))))",
        "Path": "{0}\\REQUIREMENTS.json\\Invoke-GpoRdpAllow-{1}\\",
        "Path_f": "@($env:Temp , $requirement.Version)",
        "Import": ". {0}Invoke-GpoRdpAllow.git\\Invoke-GpoRdpAllow.ps1",
        "Import_f": "@($Path , $requirement.Version)"
    }
]
```

If you have questions about working with Secure Strings, [there's lots of examples across the ether](http://stackoverflow.com/a/21744179/615422).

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
"Path": "${env:Temp}\\REQUIREMENTS.json\\Write-Log-{0}\\Write-Log.ps1",
"Path_f": "$requirement.Version"
```

The final path would be (notice the single quotes; paste it into powershell if you're confused):

```posh
'${env:Temp}\github_release_cache\Write-Log-1.1.1\Write-Log.ps1'
```

Still confused?

```posh
PS C:\> cd '${env:Temp}'
cd : Cannot find drive. A drive with the name '${env' does not exist.
At line:1 char:1
+ cd '${env:Temp}'
+ ~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (${env:String) [Set-Location], DriveNotFoundException
    + FullyQualifiedErrorId : DriveNotFound,Microsoft.PowerShell.Commands.SetLocationCommand
```

Still confused? Just trust me ... never place variables in any [expected keys](Keys). Also, consider a career change ... underwater basket weaving might suit you. :grin: