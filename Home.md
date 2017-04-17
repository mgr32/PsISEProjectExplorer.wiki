##### 1.4.0 (unreleased)

Features:
* Git / other VCS support (by adding access to shell extensions). 
Right-clicking on a tree item opens Windows Explorer context menu to enable access to shell extensions (like TortoiseGIT). Also showing system icons instead of custom ones, which allows to see the item's current Git status (if you have TortoiseGIT installed).
In order to open the builtin context menu (e.g. to add, rename or exclude an item), press CTRL when clicking.

Bugfixes / improvements:
* Drag & drop sometimes works when it shouldn't 
* Improve indexing performance - DSC with external imports
* (major code cleanup) Add dependency injection and refactor to commands
* 'Sync with Active Document' keeps resetting selection during indexing
* Additional minor bugfixes.

##### 1.3.2

* Published PsISEProjectExplorer to [PowerShell Gallery](https://www.powershellgallery.com/packages/PsISEProjectExplorer/)
