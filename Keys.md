I consider the following to be **Expected Keys**:
- [Command](#command) (required)
- [URL](#url) (required)
- [Path](#path) (required)
- [Import](#import) (optional)

**Note:** never place variables in any *expected keys*. Use the *formatter keys* to inject variables.

I consider the following to be **Formatter Keys**:
- [Command_f](#command_f) (optional)
- [URL_f](#url_f) (optional)
- [Path_f](#path_f) (optional)
- [Import_f](#import_f) (optional)

# Expected Keys

The `Command`, `URL`, `Path`, and `Import` keys are expected. These keys will be evaluated with the corresponding `_f` key, and they will be set to corresponding variable names. Formatter Keys can use other keys in the `_f` key to make more dynamic imports; see [optional keys](#optional-keys) for more information.  See [usage](Usage) for full examples.

## Command

This is an *expected, required key*. This variable will be evaluated with [Command_f](#command_f), if provided, and set to the `$Command` variable. You can use this variable in other `_f` keys. Explanation:

```powershell
$Command = $requirement.Command -f $requirement.Command_f
```

Before anything is downloaded, the `Import` key is invoked, and this key is attempted to be verified. If this key cannot be verified (is not recognized as a command), the required object is downloaded. Then, the `Import` key is re-invoked, and this key is attempted to be re-verified. If re-verification fails, `requirements.ps1` will throw and error.

### Command Verification

Command verification depends on how/if we import the command.

#### Import: .

If `Import` is `"."`, we attempt to validate with `Get-Command`. Example:

```powershell
Get-Command $Command
```

#### Import: Import-Module

If `Import` is `"Import-Module"`, we attempt to validate with `Get-Command`. Example:

```powershell
Get-Command $Command
```

#### Import: $null

If `Import` is `$null` (or not provided), we attempt to validate with `Test-Path` using `Path` and `Command`. Example:

```powershell
$PathCommand = Join-Path $Path $Command
Test-Path $PathCommand
```

**Note:** `$PathCommand` is then added to [global:REQUIREMENTS](global:REQUIREMENTS).

#### Import is Something Else

If `Import` is something else, we try `Test-Path $Command`. If that fails, we try `Get-Command $Command`.

## URL

This is an *expected, required key*. This variable will be evaluated with [URL_f](#url_f), if provided, and set to the `$URL` variable. You can use this variable in other `_f` keys. Explanation:

```powershell
$URL = $requirement.URL -f $requirement.URL_f
```

URI/URL of the zip, ps1, exe, or other file that you want to downloaded.  If the URL ends in `.zip`, then the zip file will be extracted. See the [Path](#path) Key for to know where the zip file will be extracted to.

## Path

This is an *expected, required key*. This key will be evaluated with [Path_f](#path_f), if provided, and set to the `$Path` variable. You can use this variable in other `_f` keys. Explanation:

```powershell
$Path = $requirement.Path -f $requirement.Path_f
```

This key defines the local location to place the downloaded file. If your `Path` is a folder, `Path` must end in a `\`. Explanation:

```json
"Path": "C:\\Temp\\",
```

### Zip Files

If downloading a .zip file, the .zip file extraction destination will be the *Parent* of the `Path`. Here's how we determine the *Parent*:

* If `Path` ends in '\', then the *Parent* will be the `Path`.
  * Example: `C:\a\b\c\d\e\f\g\`; the *Parent* is: `C:\a\b\c\d\e\f\g`
* If `Path` does *not* end in '\', then the *Parent* will be one level up.
  * Example: `C:\a\b\c\d\e\f\g`; the *Parent* is: `C:\a\b\c\d\e\f`
  * Practical Example: `C:\a\b\c\d\e\f\g.exe`; the *Parent* is: `C:\a\b\c\d\e\f`

### Other Files

If downloading a file other than .zip, such as a .ps1, the `Path` should be the full path, including file name, of the download destination. For example:

```json
"Path": "{0}\\github_release_cache\\Get-FolderItem-{1}\\Get-FolderItem.ps1",
"Path_f": "@($env:Temp , $requirement.Version)"
```

If the `Path` is a folder, `requirements.ps1` will look at 

## Import

This is an *expected, optional key*. This variable will be evaluated with [Import_f](#import_f), if provided, and set to the `$Import` variable. You can use this variable in other `_f` keys. Explanation:

```powershell
$Import = $requirement.Import -f $requirement.Import_f
```

This is the import command. If this key is not provided; no import will be done (useful for binary files).

If you wish to import a simple .ps1 file with a function, just set `Import` to ".". This will execute `. $Path` as the import command. Example:

```json
"Import": "."
```

Additionally, if you wish to import a module, just set the `Import` to "Import-Module". This will execute `Import-Module $Path` as the import command. Example:

```json
"Import": "Import-Module"
```

Otherwise, you will need to supply the complete import command. Example:

```json
"Import": "Import-Module {0}\\Pester.psd1",
"Import_f": "$Path"
```

# Formatter Keys

The `Command_f`, `URL_f`, `Path_f`, and `Import_f` keys are optional. Use them to format (`-f`) the corresponding keys. The `$requirement` variable refers to the current requirement; this is useful for injecting the value of one key into the value of another.

## Command_f

This is a *formatter, optional key*.

This is the [string format parameters](http://blogs.technet.com/b/heyscriptingguy/archive/2013/03/11/understanding-powershell-and-basic-string-formatting.aspx) for the [Command](#command) key. This makes things very dynamic, especially when combined with your [custom keys](#custom-keys).

Example:

```json
"Command": "{0}\\pactester.exe",
"Command_f": "$Path",
"Path": "C:\\Temp"
```

**Result:** `$Command = 'C:\Temp\pactester.exe'`

## URL_f

This is a *formatter, optional key*.

This is the [string format parameters](http://blogs.technet.com/b/heyscriptingguy/archive/2013/03/11/understanding-powershell-and-basic-string-formatting.aspx) for the [URL](#url) key. This makes things very dynamic, especially when combined with your [custom keys](#custom-keys).

Example:

```json
"Version": "1.3.1",
"URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
"URL_f": "$requirement.Version"
```

*Note: `Version` is a [custom keys](#custom-keys).*

**Result:** `$URL= 'https://github.com/pacparser/pacparser/releases/download/1.3.1/pacparser-1.3.1-win32.zip'`

## Path_f

This is a *formatter, optional key*.

This is the [string format parameters](http://blogs.technet.com/b/heyscriptingguy/archive/2013/03/11/understanding-powershell-and-basic-string-formatting.aspx) for the [Path](#path) key. This makes things very dynamic, especially when combined with your [custom keys](#custom-keys).

Example:

```json
"Version": "1.3.1",
"Path": "{0}\\github_release_cache\\pacparser-{1}-win32\\",
"Path_f": "@($env:Temp , $requirement.Version)"
```

*Note: `Version` is a [custom keys](#custom-keys).*

**Result:** `$Path= 'C:\Users\VertigoRay\AppData\Local\Temp\github_release_cache\pacparser-1.3.1-win32\'`

## Import_f

This is a *formatter, optional key*.

This is the [string format parameters](http://blogs.technet.com/b/heyscriptingguy/archive/2013/03/11/understanding-powershell-and-basic-string-formatting.aspx) for the [Import](#import) key. This makes things very dynamic, especially when combined with your [custom keys](#custom-keys).

Example:

```json
"Version": "3.3.9",
"Path": "{0}\\Documents\\WindowsPowerShell\\Modules\\Pester-{1}\\Pester.psd1",
"Path_f": "@($env:UserProfile, $requirement.Version)",
"Import": "Import-Module \"$Path\""
```

*Note: `Version` is a [custom keys](#custom-keys).*

**Result:** `$Import= 'Import-Module "C:\Users\VertigoRay\Documents\WindowsPowerShell\Modules\Pester-3.3.9\Pester.psd1"'`; then `$Import` will be invoked: `Invoke-Expression $Import`

**Warning:** if `$Path` has a space, your `Import-Module` command will fail unless you wrap `$Path` in quotes. It's good practice to always wrap the `$Path` in quotes, as shown above. [More info on this.](http://stackoverflow.com/q/22840882/615422)

# Custom Keys

Custom keys are whatever you want, and can be used to [format](http://blogs.technet.com/b/heyscriptingguy/archive/2013/03/11/understanding-powershell-and-basic-string-formatting.aspx) the other required and optional (non-formatter) keys. Custom keys are available as a key under the `$requirement` variable.

I've already given several examples setting a `Version` custom key and using the `$requirement` variable to target it. Here's a repeat of what I put in [URL_f](#url_f):

```json
"Version": "1.3.1",
"URL": "https://github.com/pacparser/pacparser/releases/download/{0}/pacparser-{0}-win32.zip",
"URL_f": "$requirement.Version"
```

**Result:** `$URL= 'https://github.com/pacparser/pacparser/releases/download/1.3.1/pacparser-1.3.1-win32.zip'`

Here's a full example of how I use might use custom keys to take notes:

```json
[
    {
        "Command": "Get-FolderItem",
        "Synopsis": "Lists all files under a specified folder regardless of character limitation on path depth.",
        "Source": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7",
        "Version": "2014.01.16",
        "URL": "https://gallery.technet.microsoft.com/scriptcenter/Get-Deeply-Nested-Files-a2148fd7/file/107404/1/Get-FolderItem.ps1",
        "Path": "{0}\\github_release_cache\\Get-FolderItem-{1}\\Get-FolderItem.ps1",
        "Path_f": "@($env:Temp , $requirement.Version)",
        "Import": "."
    }
]
```

In this example, I'm not actually using the `Synopsis` and `Source` keys for anything except notes/comments. The `Version` key is used to specify a version specific download location.