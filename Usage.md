### Concepts

* WebJEA's is controlled by a json configuration file, by default located at c:\scripts\config.json.
* Modifying WebJEA's configuration file is done through WebJEAConfig.  A module available in the [Gallery](https://www.powershellgallery.com/packages/WebJEAConfig) or via the [Repo](https://github.com/markdomansky/WebJEAConfig).
* There are a handful of top-level settings including:
  * Page Title
  * Log Parameters (by default, can be overridden per command)
  * Default Access groups (groups that will have access to all commands)
* Commands - Each command contains a name and set of optional features.
  * Synopsis - recommended only for landing pages, is a pure html section of text and works well to direct the user to where they need to go.  If specified, it will override what is found in the script.
  * Script - this is the script the form will be generated from.  It does not support Parameter Sets but does support most advanced function features
  * Onload Script - this script will run when the page for the command is loaded
  * Log Parameters - override whether this script logs parameters.
  * Permitted Groups - a list of local or domain, users or groups that should have access to this command.  The format is domain\user.
* WebJEAConfig uses basic Get/Set/New/Remove cmdlets.
  * Open the file using Open-WebJEAFile
  * Make the changes desired using Get/Set-Config and Get/Set/New/Remove-Command
  * Save the file using Save-WebJEAFile
