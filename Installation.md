## Typical/Recommended Installation

A pre-configured DSC configuration file is included with the release.  The steps below should get you to a working configuration.  Bold items in the steps below are defaults, and can be changed, but will require additional modification in the DSC Configuration.

1. [Download](https://github.com/markdomansky/WebJEA/releases) and extract to **c:\Source**.  DSCDeploy.ps1 should be in this folder.  Adjust **WebJEASourceFolder** if different.
2. Create an SSL Certificate and note the Thumbprint (no spaces, no hidden characters).
3. Create a Managed Service Account.  The DSC file uses **domain1\gmsa2$**.  Adjust as appropriate.
4. Adjust the target folders WebJEAIISURI, WebJEAIISFolder, WebJEAScriptsFolder, WebJEAConfigPath, WebJEALogPath, WebJEA_Nlog_LogFile, WebJEA_Nlog_UsageFile.  See notes below for adjusting the IIS Folder.
5. Adjust the NodeName, MachineFQDN, and CertThumbprint with the appropriate values for your server.  *If you use the MGMT1 configuration entry, it uses a different source folder.  This can be removed or modified*
6. If desired, adjust the WebAppPoolName
7. Set WebJEARemoteErrors to false.
8. On the server you are using, execute DSCDeploy.ps1

While not strictly required, a reboot is recommended, as well as running updates after deployment as several web components have been installed.

After reboot, go to https://fqdn-of-machine/webjea.
By default, machine local administrators have access to the default page.

The default page should execute, and should display a form with all of the major features of WebJEA.

# Modifying the WebJEAIISURI and WebJEAIISFolder
There is no technical requirement for WebJEA to be installed directly into a subfolder of wwwroot, however this is outside the DSC configuration.  You'll need to create a virtual directory manually or modify the DSC config accordingly.
