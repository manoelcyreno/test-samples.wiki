# How start running the tests
* Create file **defaultProperties.properties** in path `/opt/liferay/` or `C:/liferay/`
* Download the browser drivers
  * [Gecko driver](https://github.com/mozilla/geckodriver/releases/) - if you want running Firefox
  * Update firefox just for sure
  * Unzip gecko driver and put it in the path `/opt/liferay/web_drivers/` or `C:/liferay/web_drivers/`
* If you don't want to run the tests with Firefox, just change the variables in defaultProperties.properties:
  * It can be defaultGC (chrome), defaultFF (firefox) -> browser=defaultFF

# Know more on:
* Wiki of Liferay GS Selenium Commons Framework: [Wiki link](https://github.com/manoelcyreno/lfrgs-selenium-commons/wiki)
* It was used a template project made by GS-BR. [Template Project link](https://github.com/manoelcyreno/lfrgs-tests-samples).