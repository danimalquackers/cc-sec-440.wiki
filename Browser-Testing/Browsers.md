# Introduction

For this project, it's necessary to use the automation features of browsers in a slightly non-standard way. Running the browsers with [[Selenium]] and their corresponding webdrivers typically automatically disables any sort of malicious site blocking, so the below details how to re-enable this functionality, in addition to other quirks that may be faced.

# Supported Browsers

The below table details the level of support each browser has when run by the code in this project. Being fully supported means that the browser is able to be automated and to block phishing and malware sites even in this non-normal mode, and that the automation code can reliably detect sites which are blocked.

| Browser | Supported? | Notes |
|:-------:|:----------:|:-----:|
| Chrome  | ✗          | Safe Browsing is enabled with [Google Chrome](#chromechromium), however, it does not download the dataset when the browser is run. |
| Firefox | ✓          | [Firefox](#firefox) is fully supported. |
| Edge    | ✓*         | [Edge](#edge) is partially supported, but this project is not able to reliably determine whether sites have been blocked. |
| AVG     | ✓          | [AVG Secure Browser](#avg) is fully supported. |

# Chrome/Chromium

By default, Chrome and other Chromium forks disable Safe Browsing when running in Selenium. This is because the default user profile is not used, which can be solved by [setting the `user-data-dir` option](https://stackoverflow.com/questions/61602763/enable-chrome-safebrowsing-error-with-puppeteer).

```python
chrome_options.add_argument("--user-data-dir=C:\\Selenium\\profiles\\Chrome\\")
chrome_options.headless = False
```

If there is an error for `DevToolsActivePort file doesn't exist`, then try to run the browser in headless mode, which seems to fix it. Solution from [this Stackoverflow post](https://stackoverflow.com/questions/56637973/how-to-fix-selenium-devtoolsactiveport-file-doesnt-exist-exception-in-python), though the solution is the opposite of that. In the production setup, non-headless mode functions without issue.

## Known Issues

* When Chrome is run with an uninitialized data directory (which is the default for this project), the Safe Browsing dataset is never downloaded, despite Safe Browsing being enabled.

## AVG

The AVG Secure Browser is a Chromium fork with some slight differences, mainly functionality added via extensions. Thankfully, this means it can be controlled by the Chrome Webdriver. Although its installation could not be automated using Ansible (there are no MSI nor non-interactive installers available), it can be manually set up by installing and updating the browser, then downloading the corresponding Chrome Webdriver version and placing it in `C:\Selenium\drivers\chromedriver\avgdriver.exe`. Then, the below code will work to run the browser, essentially running it as a Chrome browser from a different location.

```python
avg_options = webdriver.ChromeOptions()
avg_options.binary_location = "C:\\Program Files (x86)\\AVG\\Browser\\Application\\AVGBrowser.exe" # use the AVG browser instead
avg_options.add_argument("--user-data-dir=C:\\Selenium\\profiles\\AVG")
avg_options.headless = False
```

AVG appears to have its own dataset, or may be using the Google Safe Browsing API directly rather than via a cached dataset, as pages are blocked even immediately after starting the browser for the first time.

# Edge

Edge is one of the easiest browsers to set up. It integrates with Windows Defender so that its dataset is populated already, before Edge is even started (its behavior on Linux is unknown). Like Chrome, testing may be necessary to determine the exact functional conditions, but it was necessary to run Edge in non-headless mode, with a `user-data-dir` specified. Additionally, the data directory must be readable by the current user, and critically, Edge **must not be run as LocalSystem**, such as would be the case by default when run by a service. A Virtual Service account is preferrable.

```python
edge_options.add_argument("--user-data-dir=C:\\Selenium\\profiles\\Edge")
edge_options.headless = False
```

## Known issues

* Edge seems to dynamically load its dataset, meaning sometimes pages will complete loading and then be blocked after a second or more. The testing methodology used for the other browsers may assume the page was not blocked, and therefore report an unrealistically low detection rate.

# Firefox

In order to use site blocking in Firefox, a profile folder and several flags should be set. Firefox dynamically generates a default profile name which is unique per system, so a different path should be set as the profile folder using the `--profile` option. The below code will set the profile (required to allow Safe Browsing) as well as set the flags to re-enable Safe Browsing despite the browser being in automation mode.

```python
firefox_options.add_argument("--profile")
firefox_options.add_argument("C:\\Selenium\\profiles\\Firefox\\")
firefox_options.set_preference("browser.safebrowsing.enabled", True)
firefox_options.set_preference("browser.safebrowsing.malware.enabled", True)
firefox_options.set_preference("browser.safebrowsing.phishing.enabled", True)
firefox_options.set_preference("browser.safebrowsing.provider.google.nextupdatetime", 0)
```

Firefox uses the Google Safe Browsing dataset provided by Google. However, it must first download this dataset, which takes some time after the first start of the browser. To preload the dataset, it needs some help. The following steps are easiest performed using Selenium, rather than manually executing Firefox from the command-line with the above options. By not closing drivers once the preload, this process can also force the driver to only open on hosts not already validated.

- Start Firefox with the required options and a profile directory set
- Visit the profile directory, for example `C:\Selenium\profiles\Firefox\`
- Wait for directories to begin appearing, including the folder `safebrowsing`
- Enter the `safebrowsing` folder
- Wait for the folder `google4` to appear (should take about 20 sec)

Once `google4` has appeared, regardless of any other files existing, the dataset will have been loaded, and Firefox will be able to block known malicious sites. If the host is brand-new and has not even had Firefox opened once yet, the driver creation process will take in excess of 10 seconds. Preloading typically takes 20-30 seconds beyond this.

## Known Issues

* There is an issue with calling `driver.quit()` on Firefox, which for some reason takes over a minute to finish
