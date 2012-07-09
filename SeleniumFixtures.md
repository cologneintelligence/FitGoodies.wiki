Selenium Fixtures
=================

The SeleniumFixture can be used to integrate your SeleniumTests into your fitgoodies-TestSuite (for more information about Selenium see http://seleniumhq.org/). This SeleniumTests can be recorded by Selenium-IDE which is a firefox plugin (see http://seleniumhq.org/projects/ide/).

Consider the following example:
<table>
<tr><th>fitgoodies.selenium.SetupFixture</th><td></td></tr>
<tr><td>serverHost</td><td>localhost</td></tr>
<tr><td>serverPort</td><td>6666</td></tr>
<tr><td>browserStartCommand</td><td>*firefox</td></tr>
<tr><td>browserURL</td><td>http://www.google.com</td></tr>
<tr><td>speed</td><td>0</td></tr>
<tr><td>takeScreenshots</td><td>true</td></tr>
<tr><td>start</td><td></td></tr>
</table>

The following table is recoreded by selenium-ide except that the first row is the link to our SeleniumFixture and that some commands have an prefix "AndRetry". Commands that ends with "AndRetry" will be send the selenium-server repeatedly in the case that the outcome is not "OK". After some configurable timeout an Error-Report is produced and the next command will be executed. In The report below it is seen that for some of this commands one of 60 and for some two of 60 attempts were done. This feature is very useful hence selenium dosen't know when the button or link or whatever is available on the page which is beeing tested and which is going to be loaded.

<table>
<tr><th>de.cologneintelligence.fitgoodies.selenium.SeleniumFixture</th><td></td><td></td></tr>
<tr><td>open</td><td>/</td><td></td></tr>
<tr><td>click</td><td>id=lst-ib</td><td></td></tr>
<tr><td>typeAndRetry</td><td>id=lst-ib</td><td>selenium</td></tr>
<tr><td>clickAndRetry</td><td>link=Selenium IDE Plugins</td><td></td></tr>
<tr><td>click</td><td>force screenshot production</td><td></td></tr>
<tr><td>open</td><td>/</td><td></td></tr>
<tr><td>typeAndRetry</td><td>id=lst-ib</td><td>screenshot</td></tr>
<tr><td>clickAndRetry</td><td>link=Screenshot - Wikipedia</td><td></td></tr>
<tr><td>click</td><td>force second screenshot production</td><td></td></tr>
</table>

Assuming your selenium-server is running on localhost under port 6666 this Selenium Fixture will start your browser go to google.com enter "selenium" into the search field and click on the link "Selenium IDE Plugins" etc. The next click is "force screenshot production" and will produce a selenium error. This will let SeleniumFixture to create a screenshot (unless it is not configured in the ablove SetupFixture) of the browser under test. This screenshot is saved in a file which will be linked finaly in the report page. This is the fitgoodies output of the above example:

![Output of the selenium plugin](screenshots/seleniumout.png)

The first snapshot-link in the above example links to the following screenshot (the second one is not attached):

![Screenshot of the selenium fixture](screenshots/seleniumscreenshot.png)