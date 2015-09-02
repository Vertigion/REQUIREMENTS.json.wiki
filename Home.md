This is a simple script that reads a REQUIREMENTS document (aka: *REQUIREMENTS.json*) file and does the necessary installs and imports. Think of it like a slightly more complex version of [Python's REQUIREMENTS.txt](https://pip.readthedocs.org/en/1.1/requirements.html) that's used with pip.

**Why not just make a *REQUIREMENTS.txt* file?** Python's PIP can get away with it because there's a directory/listing it can look names up in. Since I neither provide nor want to provide a directory/listing, the *REQUIREMENTS.json* needs download and destination information from you.

**Why not just use [PsGet](http://psget.net)?** There's nothing wrong with [PsGet](http://psget.net), for modules. However, I wanted something that:

* Is simple to implement per script.
  * *PsGet* is very simple to implement; like *REQUIREMENTS.json*.
* Handles more than just Modules; such as ps1 files, exe files, dll files, etc.
  * *PsGet* is limited to modules.
* I didn't want to manage a directory listing of available imports.
* Could easily see and manage requirements in a separate file, like [Python's REQUIREMENTS.txt](https://pip.readthedocs.org/en/1.1/requirements.html).