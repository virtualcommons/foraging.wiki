# Java WebStart
In order to run Java WebStart applications you will need to add your experiment server address to the [Java Site Exception 
List](https://www.java.com/en/download/faq/exception_sitelist.xml) for each client computer.

1. Bring up the Java Control Panel ([Windows instructions](https://www.java.com/en/download/help/win_controlpanel.xml), [Mac instructions](https://www.java.com/en/download/help/mac_controlpanel.xml) and [Linux instructions])(https://www.java.com/en/download/help/enable_console_linux.xml)
2. Click on the `Security` tab
3. Click the `Edit Site List` towards the bottom right corner of the tab
4. Click the `Add` button
5. Enter your `server.address` including the http:// or https:// protocol, e.g., http://example.com:8080 and click `OK`
6. You'll see a warning if you used http:// - click OK to ignore it.
7. Click OK to close the control panel. While you are there you may want to enable the Java console on a few client computers to help debug by clicking to the `Advanced` tab and select the `Show console` radio button under `Java console`.