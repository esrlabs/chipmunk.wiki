Logviewer can be used remotely to grab logs, for example using Raspberry Pi. In most cases it looks like:
- Raspberry PI connected to device.
- Logviewer on Raspberry PI service grab logs from some stream (for example serial-port)

# Download sources
Install git
```
sudo apt install git
```
Download sources form github
```
git clone https://github.com/esrlabs/logviewer.git
```
# Using as web-service

Logviewer can be installed as nodejs service (provides access to serial ports and terminal) and HTML client (provides client of logviewer). It makes possible to use logviewer remotely, for example with Raspberry Pi and connect to logviewer via Wi-Fi network, which can be provided by Raspberry Pi.

## Installation Logviewer nodejs service

Requirements: 
* node >= 6
* npm >=5

### Linux 

1. Install nodejs and npm
```
sudo apt install node npm
```

2. Upgrade nodejs to last stable version (for example it's actual for ubuntu and can be postponed for arch linux)
```
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

3. Install `forever` utility (this utility will care about starting logviewer as nodejs service and rebooting it, if it's crashed) 
```
sudo npm install forever --global
```

4. Configure automatic start of logviewer. It will be needed, because with using Raspberry Pi device will be switched on/off many times and much more comfortable if logviewer will start automatically. 

Find startup script and modify it if for your OS if it's needed:
```
~/logviewer/app/server/logviewer-startup.sh
```
Go folder with startup script
```
cd ~/logviewer/app/server
```
Now configure startup (note next actions can be different for your OS)
```
sudo chmod +x ./logviewer-startup.sh
sudo cp ./logviewer-startup.sh /etc/init.d
sudo update-rc.d logviewer-startup.sh defaults 100
```

> Pay your attention. Based on settings of your OS access to serial port can require `root` rights. That's why as default logviewer service will be started as `root`. If you have other settings - change `logviewer-startup.sh` script.

5. Configure port of service
Logviewer will use some port (default 8082 for HTTP and 80 for WS (WebSocket)) 
```
cd ~/logviewer/app/server
nano ./config.js
```
Setup ports as you need:
```
    HTTP_PORT       : '8082',
    WS_PORT         : '80'
```
6. Restart

## Connection to logviewer service
Now logviewer service will start automatically. You can use and desktop logviewer and web-client of logviewer to connect.
1. Open settings
![](https://github.com/esrlabs/logviewer/blob/master/doc/images/service-connection-settings.png)

2. Setup connection
![](https://github.com/esrlabs/logviewer/blob/master/doc/images/service-connection-dialog.png)

## Background monitoring (collecting logs)
The idea of usage logviewer service is: collection logs from some stream. For example, if logviewer is installed on Raspberry Pi, you can configure it once and each time when you will plugin Raspberry Pi to some device, logviewer will start collecting logs from it. Such feature named `monitor service`.

1. Connect to logviewer service like it was described before.
2. Open monitor settings
![](https://github.com/esrlabs/logviewer/blob/master/doc/images/monitor-settings.png)
3. Configure source of data
![](https://github.com/esrlabs/logviewer/blob/master/doc/images/monitor-settings-dialog.png)

After you will configure source of data, logviewer will start read data. Logviewer will not block source (for example serial-port) and you still have possibility to open same port with logviewer and discover it run-time.

All logs files will be saved into
```
~/logviewer/logs/files
```

But you have possibility discover it also with logviewer:
![](https://github.com/esrlabs/logviewer/blob/master/doc/images/Screen%20Shot%202018-04-10%20at%2000.42.34.png)

## Installation Web-Client of Logviewer
In addition you can install web client of logviewer to have access to it via browser like: `http://100.100.100.100`. It's very comfortable with Raspberry Pi for example, because Raspberry has Wi-Fi and you can connect to it and open logviewer with tablet or smartphone and discover logs run-time.

1. Go to web-client sources folder
```
cd ~/logviewer/app/client
``` 
2. Install environment (it's needed only for compilation of sources)
```
npm install
```
3. Compile web-client 
```
./node_modules/.bin/gulp
```

Now you have compiled web-client in:
```
~/logviewer/app/client/build
```

Based on which server you will use (apache or nginx) copy everything from this folder to destination folder.

Web-client doesn't require any online sources or server stuff. It's only collection of static JS, CSS and HTML files. So everything what you need to configure on server - define start point - `index.html`

 
