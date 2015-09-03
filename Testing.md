While you're configuring your *REQUIREMENTS.json* you can test with this process:

```powershell
PS > cd C:\MyProject
PS > Test-Path .\REQUIREMENTS.json
True
PS > Invoke-Expression (Invoke-WebRequest 'https://raw.githubusercontent.com/UNT-CAS-ITS/REQUIREMENTS.json/v1.2/requirements.ps1' -UseBasicParsing).Content
```

Look for errors. Test if your command exists.  You can also look at the [global:REQUIREMENTS](global%3AREQUIREMENTS) variable to see how your formatters (`_f` keys) ended up evaluating.