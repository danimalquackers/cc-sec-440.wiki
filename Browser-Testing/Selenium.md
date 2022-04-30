# Introduction

Selenium Grid is a client-server distributed browser automation framework, allowing for a hub to control the browsers on multiple nodes. It can be controlled using libraries for many languages, including Python, which was used for this project.

# Architecture

One server must act as the Hub, to which nodes will connect. This is often also where the browser automation code is run from, but it can be run anywhere so long as the Selenium Grid API is reachable on the hub.

# Installation

## Linux

First, install the latest OpenJDK runtime. Then, create a new user which will run the Selenium Grid Hub service.

```bash
sudo useradd -md /opt/selenium --system selenium
```

Then, download and move the Selenium Server `.jar` file from https://www.selenium.dev/downloads/, and place it into `/opt/selenium/`. Rename it to `selenium-server.jar`. Next, create the following Systemd service definition in `/etc/systemd/system/selenium-grid.service`. This service definition is based on the [one from GitHub user jesg](https://github.com/jesg/systemd-units/blob/master/selenium/selenium.grid.hub.service).

```ini
[Unit]
Description=Selenium Grid
After=syslog.target network.target

[Service]
Type=simple
User=selenium
Group=selenium
EnvironmentFile=-/etc/default/selenium-grid
ExecStart=/usr/bin/java -jar $JAVA_OPTS /opt/selenium/selenium-server.jar $SELENIUM_GRID_ROLE $SELENIUM_GRID_ARGS

[Install]
WantedBy=multi-user.target
```

Then, create the environment file at `/etc/default/selenium-grid`, and use it in the following steps to configure Selenium Grid. Once complete, start and enable the service with `sudo systemctl enable --now selenium-grid`.

## Windows

First, download and install the latest Java runtime, as well as [NSSM](https://nssm.cc/), the Non-Sucking Service Manager. Then, create the folder `C:\Selenium\` and download the Selenium Server `.jar` file from https://www.selenium.dev/downloads/ to it, and rename the file to `selenium-server.jar`. Next, run the following command in an Administrator command prompt to set up a new Windows service which will run the Grid Server.

```batch
.\nssm.exe install "Selenium Grid" "C:\Program Files\Common Files\Oracle\Java\javapath\java.exe" "-jar C:\Selenium\selenium-server.jar %selenium_grid_role% %selenium_grid_args%"
```

Then, the role and arguments can be set using NSSM:

```batch
.\nssm.exe set "Selenium Grid" AppEnvironmentExtra KEY=VALUE
```

Alternatively, NSSM comes with a GUI editor for services.

```batch
.\nssm.exe edit "Selenium Grid"
```

You can also change options like `AppStdout` and `AppStderr` to log application output to files using either the visual editor or `nssm.exe set`. Then, run `nssm.exe start "Selenium Grid"` to start the service.

# Configuration

## Hub

Set the following environment variables to configure the Grid server as a Hub.

```ini
SELENIUM_GRID_ROLE=hub
```

Once started, a web interface will become available in the root of the webserver, listening on port 4444 by default. This will display the status of registered nodes.

## Node

Set the following environment variables to configure the Grid server as a Node.

```ini
SELENIUM_GRID_ROLE=node
SELENIUM_GRID_ARGS=--config selenium.toml
```

# Browsers

Create a new file called [`selenium.toml`](https://www.selenium.dev/documentation/grid/configuration/toml_options/), this will hold the configuration which would otherwise be passed in using command-line arguments. Inside, add the following block.

```toml
[node]
hub = "http://<ip>:4444/grid/register"
detect-drivers = false
```

The `detect-drivers` option prevents Selenium from autodetecting and applying default settings for the browsers. For each browser that should be controlled by the node, add a section like the below to the file.

```toml
[[node.driver-configuration]]
display-name = "Edge"
driver-path = "C:\\Selenium\\drivers\\edgedriver\\msedgedriver.exe"
max-sessions = 1
stereotype = '{"browserName": "msedge"}'
```

This will add a single Edge instance, which cannot be scaled up beyond one instance. The `stereotype` option is used to match a configured driver. Drivers can be loaded using the `-Dwebdriver.msedge.driver=C:\Selenium\drivers\msedgedriver.exe` option after `java` command and before `-jar selenium-server.jar`. Then, create a folder called `drivers` within the Selenium folder. Download the webdrivers for the correct version of each browser on the system, and place them in this folder.

## Blocked Page Detection

One of the simplest ways to detect a blocked website is using the following JavaScript snippet:

```js
return window.origin
```

The `origin` of the webpage normally contains the URL of the page. However, when a site is blocked and a warning is shown, the page has not technically been loaded. Thus, origin will simply be `null`. Thus, the following Selenium code can be used to detect a blocked site, quite efficiently.

```python
origin = driver.execute_script("return window.origin")
print(origin == "null")
```