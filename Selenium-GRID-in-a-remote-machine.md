1. Configure one machine that your selenium will be running
1. Install the browser latest version that the selenium GRID will be running
1. Download of the driver that the browser installed on step above.
1. Install the java JDK, I recommend the java JDK latest version.
1. Download the selenium server standalone jar file
1. Create one folder on the selenium GRID machine:
   1. Move the browser driver to this folder.
   1. Move the selenium server standalone jar file to this folder.
   1. Create a JSON files:
      1. Hub.json: This file must contain the configuration below:
> {
<br> "host": "10.0.40.32",
<br> "port": 4444,
<br> "newSessionWaitTimeout": -1,
<br> "servlets" : [],
<br> "prioritizer": null,
<br> "capabilityMatcher": "org.openqa.grid.internal.utils.DefaultCapabilityMatcher",
<br> "throwOnCapabilityNotPresent": true,
<br> "nodePolling": 5000,
<br> "cleanUpCycle": 5000,
<br> "maxSession": 15,
<br> "jettyMaxThreads":-1
<br> }

      b. Node.json: This file must contain the configuration below:
> {
<br> "capabilities":[
<br> {
<br> "platform": "WINDOWS",
<br> "browserName": "firefox",
<br> "maxInstances": 10,
<br> "seleniumProtocol": "WebDriver"
<br> }
<br> ],
<br> "maxSession":15,
<br> "port":5555,
<br> "host":"10.0.40.32",
<br> "register":true,
<br> "registerCycle": 5000,
<br> "hub":"http://10.0.40.32:4444"
<br> }
7. Start the Hub.json and the Node.json
   1. Use the command to start Hub.json: `java -jar <path to selenium-server-standalone jar file> -role hub -hubConfig <path to hub.json file>`
      1. Example: `java -jar C:\selenium\selenium-server-standalone-3.0.1.jar -role hub -hubConfig C:\selenium\hub.json`
   1. Use the command to start Node.json: `java -jar -Dwebdriver.gecko.driver=<path to geckodriver to use the Firefox browser> <path to selenium-server-standalone jar file> -role node -nodeConfig <path to node.json file>`
      1. Example: `java -jar -Dwebdriver.gecko.driver=C:\selenium\<PROJECT>\geckodriver.exe -Dwebdriver.ie.driver=C:\selenium\<PROJECT>\IEDriverServer.exe -Dwebdriver.chrome.driver=C:\selenium\<PROJECT>\chromedriver.exe C:\selenium\selenium-server-standalone-3.0.1.jar -role node -nodeConfig C:\selenium\nodes<PROJECT>.json`
8. Change the value of the parameter "SeleniumGridMachine" on defaultProperties.properties, to use the right IP to connect on Selenium GRID Machine.
   1. For example: `SeleniumGridMachine=http://<SERVER>:5555/wd/hub`
9. Run the tests.