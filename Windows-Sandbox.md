# Enabling

The Windows Sandbox was added in the May 2019 update to Windows 10 (1903), so versions older than this will not have the option to enable it.

The Windows Sandbox can be enabled in two different ways. First, by opening the `Turn Windows features on or off` applet, and checking the `Windows Sandbox` box, or alternatively, by running the PowerShell Cmdlet `Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -All -Online`. It can be removed either by going back and unchecking it, or running the `Disable-WindowsOptionalFeature` Cmdlet with the same arguments except `-All`.

Once complete, restart the computer to finalize the installation.

**Note that the SID inside Windows Sandbox is apparently not generalized along with the host, so you still have to be careful running more than one cloned VM.**

# Configuring

In order to install apps and transfer files to the disposable virtual machine, create a new file with the `.wsb` file extension. Inside that file, enter the following contents:

```xml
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

These will set up a shared folder mapping, and instruct Windows Sandbox to execute a script within that shared folder on startup. Make sure `C:\Transfer\` exists on the host, then create a file called `install.bat` inside of it. By also placing installer files alongside the installation script, you can run installers automatically on startup of the sandbox. The best way to do this is using MSI installers, which can be run in the background during the startup of the sandbox. For example, these can be downloaded for the following apps:

* 7-Zip: https://www.7-zip.org/download.html
* Chrome: https://chromeenterprise.google/browser/download/#windows-tab
* Firefox: https://www.mozilla.org/en-US/firefox/all/#product-desktop-release
* Thunderbird: https://www.thunderbird.net/en-US/thunderbird/all/

Then, simply edit `install.bat` to add the following install commands (this will install every MSI in the Transfer folder). The use of `/qn` instructs the installer to not show any GUI during unattended installation. This script does not guarantee that the files will be installed in a particular order, since the files will be enumerated using the default Windows sorting. Once all installations are finished, a message will pop up indicating the completion.

```bat
cd C:\Transfer\
FOR %%i IN (*.msi) DO %%i /qn
msg WDAGUtilityAccount All applications installed!
```

Other programs may use more complex deployment methods, but most can still be installed from a script. For example, in order to install the Office suite, one can use the [Office Deployment Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=49117), which once extracted can be used to install Office by passing in an included XML configuration.

```bat
.\officedeploymenttool.exe /extract:C:\Office /quiet
C:\Office\setup.exe /configure C:\Office\configuration-Office2021Enterprise.xml
```

This will not perform a completely hidden installation, but the Office installer will minimize itself.

## Portable Apps

Another option for running sandboxed apps, but without having to wait for installation, is to use the PortableApps Platform or otherwise portable version of apps (apps which need not be installed, and can simply be run from a downloaded executable or ZIP file). To achieve this, install the [PortableApps Platform](https://portableapps.com/download). During installation, choose the option to download apps to a custom location, then create and choose the folder `C:\PortableApps\`. Then, the launcher installed to that folder can be used to install new portable apps from the portableapps.com directory. Then, simply add the following folder mapping to the `sandbox.wsb` file:

```xml
<MappedFolder>
	<HostFolder>C:\PortableApps</HostFolder>
	<SandboxFolder>C:\PortableApps</SandboxFolder>
	<ReadOnly>false</ReadOnly>
</MappedFolder>
```

Optionally, add `C:\PortableApps\Start.exe &` to the beginning of the `install.bat` script to start the PortableApps Start menu on sandbox startup. Then, apps installed either on the host or the guest using the PortableApps Platform will be accessible via the PortableApps Start menu, found in the `C:\PortableApps` folder. Note that apps should not be run concurrently on the host and the guest, as some apps will persist state to the PortableApps folder and this may corrupt that state.

## Installed Apps

Another option is to simply pass through the `Program Files` folders of installed apps. For example, passing through `C:\Program Files\Google\Chrome\` almost makes it seem like Chrome is installed inside the sandbox. Unfortunately, this solution can be needlessly complex and cause issues. With something as simple as Chrome, doing so means it will not have access to the AppData folders used to keep track of cookies, history, cache, and other user data. Additionally, other parts of the application such as the Google Update Helper are not passed through and will not run inside the sandbox, but perhaps worst of all, apps made available through this method will not be shown in the sandbox's Start menu, and have to be manually opened from their installation location. It is unknown how any given app will behave when "installed" using this method.

### Start Menu

One way to make passed-through programs more convenient to access is to use a small script to add Start Menu shortcuts to the program. There are two ways this could be done: generating the shortcuts by hand and using a script to add them, or having the script auto-generate them, though the latter picks up many more executables than expected. Note the documented method does not pin them to the Start Menu, merely adding shortcuts to the list of all applications. The code must be added to the already existing script or called from it, since Windows Sandbox only supports having a single logon command.

```batch
set startMenuLocation=%USERPROFILE%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\

cd Shortcuts
for %%j in (*.lnk) do copy "%%j" "%startMenuLocation%"
cd ..
```

Then, simply create shortcuts to the relevant executables in the new `Shortcuts` folder, and since the locations match the inside of the sandbox as well, they will be populated in the Start Menu.

## Modifying the Base Image

While working on projects for another class, I noticed that FTK Imager showed a hidden volume on the system, `C:\ProgramData\Microsoft\Windows\Containers\BaseImages\0bc984dc-7cb4-427a-8065-d94dfe35b9b6\BaseLayer\`. Navigating to this revealed a folder containing the base image for Windows Sandbox, including pre-created registry hives and the `WDAGUtilityAccount` user folder. I thought it might be possible to modify this image to customize the Sandbox. Unfortunately, that specific folder is not editable, and is not even readable by normal users. Although I could view the files from an administrative Command Prompt, I couldn't write any files to the volume, even after escalating to SYSTEM using PSExec. If I attempted to write any files to this hidden volume, the result was always the same error, "The media is write protected". If it was possible to write to this location it may have been possible to add files and registry keys that would exist upon startup (for all sandbox configurations). Unfortunately, the only way to customize the Sandbox so far is using scripts and mapped folders, and it does not appear to be possible to remove the write protection from the base image.

# Using

Once configured, simply double-click the `.wsb` file to start the customized sandbox. You can then copy files between the sandbox and the host (if protected mode is not enabled), and even deploy malware inside it. It behaves mostly normally like a Windows desktop, with the main exception being that the user inside the sandbox is an Administrator with UAC turned off.

You can also pass through the local documents or any other folder to the guest user profile, allowing documents or media to be shared between guest and host.

```xml
<MappedFolder>
	<HostFolder>C:\Users\<username>\Documents</HostFolder>
	<SandboxFolder>C:\Users\WDAGUtilityAccount\Documents</SandboxFolder>
	<ReadOnly>false</ReadOnly>
</MappedFolder>
```

**Note that there appears to be a bug when Windows Sandbox is started and closed multiple times which zeroes out the storage on a small drive. Restarting the computer is the only way to fix this issue.**

## Malware Detonations

* [LSASS Dumper](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=294e459d-5be5-4528-ad3b-ae44001f9d10)
* [Ransomware](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b75c0218-aedf-4bdb-9966-ae44001ac6ea)