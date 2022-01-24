# Enabling

The Windows Sandbox was added in the May 2019 update to Windows 10 (1903), so versions older than this will not have the option to enable it.

The Windows Sandbox can be enabled in two different ways. First, by opening the `Turn Windows features on or off` applet, and checking the `Windows Sandbox` box, or alternatively, by running the PowerShell Cmdlet `Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -All -Online`. It can be removed either by going back and unchecking it, or running the `Disable-WindowsOptionalFeature` Cmdlet with the same arguments except `-All`.