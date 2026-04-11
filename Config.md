# Config File

## How to modify config.json

For simplicity, `config.json` no longer uses the WebJEAConfig module.  You'll need to know just a bit of JSON, but the starter config file shows most of the options.

Instead, `config.json` now uses a defined schema.  Visual Studio Code with the JSON extension adds validation and error checking, but you'll need to enable the schema.

In VS Code, open preferences `Ctrl-,`, and type `json.schemaDownload.trustedDomains`.  Then add `https://raw.githubusercontent.com/markdomansky/WebJEA/refs/heads/master/schemas` to the list of trusted schema sources.

## Top-level config

Settings at the top-level of the config file apply to all scripts.

* PermittedGroups - These groups must be specified using netbios format (domain\samaccountname)

* ShowVerbose - Only available at the top-level, this exposes the Verbose checkbox.

