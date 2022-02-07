# Installing

Sandboxie can be downloaded and installed from their [GitHub Releases](https://github.com/sandboxie-plus/Sandboxie/releases/) page. It comes in two flavors, Plus and Classic, where Plus mainly uses a modern Qt5-based GUI, though the underlying feature set is reasonably similar. Sandboxie can also be installed via [Chocolatey](https://community.chocolatey.org/packages/sandboxie-plus), though this version lags slightly behind those available on GitHub.

For manual setup, ensure that the option to `Install Sandboxie-Plus on this computer` is chosen, rather than the portable installation. The installer will also ask whether to add a sandboxed web browser to the desktop, whether to run Sandboxie at startup, and whether to add a context menu item to run applications in the sandbox. Once the installation is complete, run SandMan (either by checking the box in the installer or visiting the Start Menu and choosing `Sandboxie-Plus`) to begin configuring the sandbox.

At this point, there should be a shortcut on the desktop to start a sandboxed web browser (the default browser, usually Internet Explorer).

# Configuring

Once SandMan is started, an icon will appear in the notification tray. Right-clicking on this icon will show a context menu with a few quick actions, including terminating running sandbox processes and exiting the sandbox. Click on `Show/Hide` to open the configuration tool.

Settings and tools for sandboxes can either be edited by right-clicking on the sandbox in the SandMan configuration tool, or by right-clicking on the sandbox in the context menu in the notification tray. The menu options for either are identical.

## Boxes

Sandboxie by default ships with a single isolation environment (box), called `DefaultBox`. However, it may be desirable to separate applications into their own boxes, which can be accomplished by right-clicking within the list of boxes, or going to the Sandbox menu, and choosing `Create New Box`. There are a number of default sandbox types, including `Standard Isolation Sandbox`, which performs basic program isolation (preventing one program from calling another) and can recover file modifications in some locations, and `Security Hardened Sandbox`, which is suitable for working with untrusted software. For the purposes of testing Sandboxie, I created a box called `Browsing` for Chrome, IE, and Firefox, one called `Mail` for Outlook and Thunderbird, and `Malware`, a hardened sandbox for detonating malware. Note that all but the above types of sandboxes are restricted to paying supporters of the Sandboxie Plus open-source project.

Double-click on any of the sandboxes to edit its settings. The defaults for each sandbox are generally fine to leave, such as putting an indicator in the title of sandboxed windows and giving the windows a border when the title bar is hovered over (this can be observed by opening the Sandboxed Web Browser from the Desktop). Options which would be dangerous to change for security reasons are marked with `(Security Critical)` in bold.

## Recovery

Along the left side of the settings window, the File Recovery options allows for selecting folders which should be snapshotted and monitored for changes so that malicious file writes can be rolled back. In case of an infection or accidental modification/deletion, the files can then be rolled back, either by right-clicking on the sandbox and choosing `Recover Files` or by enabling Immediate Recovery in the settings, which prompts when it detects files are changed. Note that due to an apparent bug in Sandboxie, in the current version, the files may end up as 0B (empty) files if they are restored, which could potentially destroy data preserved on the "host" system. Before performing particularly risky actions, it may also be a good idea to take a snapshot by right-clicking on the sandbox and opening the `Snapshots Manager`. Snapshots freeze the state of files in monitored folders, making it easier to revert to older versions, so it's a good idea to also periodically take snapshots.

## Programs

To add programs to the sandbox, one method is to go to `General Options > Run Menu` and click on `Add program`. To add Internet Explorer, for example, simply enter `iexplore` in this box. Alternatively, click on the dropdown to the right of the button to browse for a program. Once selected and when prompted, enter the name for this program as it should be shown by Sandboxie. For some unknown reason, it takes some time for this entry to appear in the Run menu (shown by right-clicking on a sandbox).

Another option for adding programs is to use the Forced Programs feature. In the settings, under `Forced Programs`, adding an application means that as long as Sandboxie is running, the application will be forced to start within the sandbox. This is desirable for high-risk applications such as mail clients and browsers, so that the program cannot be accidentally started outside of the sandbox. Another method of preventing applications from being run in the wrong environment is to modify the `Start Restrictions` settings, which limit the applications that can run inside the sandbox, including or excluding the entries.

## Restrictions

For sandboxes requiring high security, a few restrictions should usually be put in place. First, Sandboxie can restrict access to the network adapters, by blocking access in the `Internet Restrictions` settings tab. Another option is to modify the `Resource Access` Rules and Policies. Rules allow for restricting access to individual files, folders, registry keys, COM objects, and others, while policies are built-in restrictions such as Privacy Mode (only available to supporters), which blocks access to all but a few generic files and folders (`C:\Windows\`, `C:\Program Files\`), and limited registry access. Which rules and policies to use depends entirely on the use case for the sandbox.

For running browsers and mail clients, few modifications are needed. Firewall rules can be added to limit internet access, but network access cannot be cut off entirely for these programs. Implementing resource access rules or policies might work, but could limit functionality like saving downloaded files.

# Using

Even in the default, less-secure configuration, Sandboxie provides a surprising amount of security from malware. During testing, I ran two types of malware in the Sandbox: an LSASS dumper and a simple ransomware. In both cases, Sandboxie prevented damage to the system very effectively. Despite trying multiple different LSASS dumpers which were confirmed working on a normal host system, when run inside the sandbox, even given UAC Administrator, no dumpers were able to successfully create an LSASS dump. I suspect this is because Sandboxie prevents accessing and modifying other processes, so there was no way to kill the LSASS process and generate a dump, even indirectly. While Sandboxie didn't prevent the execution of the ransomware, and it successfully encrypted many files, these files were only modified inside the sandbox's overlay filesystem, so remediating the malware was as simply as reverting to a previously taken Sandboxie snapshot, and the files on the host system were never even modified in the first place.

## Malware Detonations

- [LSASS dumper](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=915fc375-f453-4efa-a988-ae330031eff8)
- [Ransomware](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a62bc2e6-c367-4ec0-a2d5-ae3300282b6d)

# References

Further documentation for Sandboxie Plus can be found on their [GitHub.io page](https://sandboxie-plus.github.io/sandboxie-docs/).