REQUIREMENTS.json is a pre-requisites downloader and extractor (given a .zip). Think of it like Python's REQUIREMENTS.txt, but without requiring [pip, a central repository of modules/extensions](https://pypi.python.org).

All functionality is done in a [single, simple script](requirements.ps1). This script reads your REQUIREMENTS.json file and downloads (if not already present at the location that you specify), imports, and verifies that your script's requirements are available for use by your script.

**Why not make it as simple as the *REQUIREMENTS.txt* file?** [Python's PIP](https://pypi.python.org) can get away with it because there's a directory/listing it can look names up in. Since I neither provide nor want to provide a directory/listing, the *REQUIREMENTS.json* needs download and destination information from you.

**Why not just use [PsGet](http://psget.net)?** There's nothing wrong with [PsGet](http://psget.net), for modules. However, I wanted something that:

* Is simple to implement per script.
  * *PsGet* is very simple to implement; like *REQUIREMENTS.json*.
* Handles more than just Modules; such as ps1 files, exe files, dll files, etc.
  * *PsGet* is limited to modules.
* I didn't want to manage a directory listing of available imports.
* Could easily see and manage requirements in a separate file, like [Python's REQUIREMENTS.txt](https://pip.readthedocs.org/en/1.1/requirements.html).
  * In order to accomplish the same thing using *PsGet*, your script would have to contain the install command for *PsGet* and the install commands for each module your want to install.
  * *REQUIREMENTS.json* requires one line in your script, and a separate file for managing your requirements, , like [Python's REQUIREMENTS.txt](https://pip.readthedocs.org/en/1.1/requirements.html).