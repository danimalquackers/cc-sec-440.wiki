# Enabling

The Windows Sandbox was added in the May 2019 update to Windows 10 (1903), so versions older than this will not have the option to enable it.

The Windows Sandbox can be enabled in two different ways. First, by opening the `Turn Windows features on or off` applet, and checking the `Windows Sandbox` box, or alternatively, by running the PowerShell Cmdlet `Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -All -Online`. It can be removed either by going back and unchecking it, or running the `Disable-WindowsOptionalFeature` Cmdlet with the same arguments except `-All`.

Once complete, restart the computer to finalize the installation.

# Configuring

In order to install apps and transfer files to the disposable virtual machine, create a new file with the `.wsb` file extension. Inside that file, enter the following contents:

```xml
<Networking>Disable</Networking>
<MappedFolders>
	<MappedFolder>
		<HostFolder>C:\Transfer</HostFolder>
		<SandboxFolder>C:\Transfer</SandboxFolder>
		<ReadOnly>true</ReadOnly>
	</MappedFolder>
</MappedFolders>
<LogonCommand>
	<Command>C:\Transfer\install.bat</Command>
</LogonCommand>
```

These will set up a shared folder mapping, and instruct Windows Sandbox to execute a script within that shared folder on startup. Make sure `C:\Transfer\` exists on the host, then create a file called `install.bat` inside of it. By also placing installer files alongside the installation script, you can run installers automatically on startup of the sandbox.