### System Requirements

The system requirements are pretty flexible and will depend on usage.

# Windows Server 2016 Core/Desktop
WebJEA has only been tested with 2016 and PowerShell v5.1.  It should work with Windows 2012/R2 with PS v4, but it hasn't been tested and won't be actively supported.

# Service Account
The included DSC config files assume Managed Service Account.  If you choose a typical user account, you will need to modify the DSC configuration or manually enter the credentials in the AppPool configuration.

# Optional: Certificate
The DSC config files also assume you will use a certificate.  It is not technically required, but if you pass sensitive data to or from the user, you may be exposing that to untrusted networks.

# CPU/RAM Requirements
There are no firm requirements on CPU/RAM usage beyond the Microsoft recommendations for Windows Server 2016.  Usage will drive requirements.  It has been demonstrated to work on 1 CPU and 1 GB of RAM and runs reliably on 2 CPU with 4 GB of RAM.

# Disk Requirements
The disk requirements are a few MB beyond your base Windows installation.  What you do in PowerShell will drive the disk requirements.

