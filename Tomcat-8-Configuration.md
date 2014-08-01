### Customizing the context root of a web application on Tomcat 8.0.9

By default Tomcat will set up the context root of your war same as the war file name. You may want to change it. If your app is named **myApp.war** and you want to change the context root to **yourApp** then follow the following steps.

1. Create a file called **yourApp.xml** in **\<CATALINA_HOME\>/conf/Catalina/localhost**.
2. Paste the following contents into the file and save it.

```xml
<?xml version='1.0' encoding='utf-8'?>
<Context path="" docBase="../../webapps/myApp">
    <!-- Default set of monitored resources -->
    <WatchedResource>WEB-INF/web.xml</WatchedResource>
</Context>
```
_Note that **.war** suffix is not included in the app name specified in docBase._
<br/><br/>
Changes should take effect immediately but if they don't, restart Tomcat. You can now access your app at-

```HTML
http://localhost:8080/yourApp
```