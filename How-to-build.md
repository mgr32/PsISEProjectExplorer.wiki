#### How to build

* Open PsISEProjectExplorer.sln.
* Select 'Release' configuration.
* Build Solution (F7).

It will create output in bin\Release directory.

#### How to debug

* Ensure you don't have PsISEProjectExplorer module in your profile directory (see Debug_LoadToIse.bat).
* Open PsISEProjectExplorer.sln.
* Select 'Debug' configuration.
* Start Debugging (F5). It will run Powershell ISE with Debug_LoadToIse.ps1 opened.
* Run Debug_LoadToIse.ps1 in Powershell ISE (F5). It will start PsISEProjectExplorer in debug mode.