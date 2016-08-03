# Execution Prerequisites

In order to execute the GebSpock Project Template Tests locally on a machine, the GebSpock Project Template git project must be downloaded on that machine and the desired and project-supported internet browsers and their drivers must be installed on that machine.

## Installing Browsers and Drivers

These instructions are based specifically on installation on MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 (Yosemite).

### Installing HtmlUnit

The headless HtmlUnit browser and its driver are bundled with Selenium WebDriver and do not need any additional installation.

### Installing Firefox

#### Installing Firefox Browser

The Firefox browser can be downloaded from the Mozilla Foundation at [https://www.mozilla.org/firefox](https://www.mozilla.org/firefox).  

Older versions of the Firefox browser can be found at  [https://ftp.mozilla.org/pub/firefox/releases/](https://ftp.mozilla.org/pub/firefox/releases/). 

<table>
  <tr>
    <td><strong>NOTE:</strong> New versions of Firefox are often not supported on an older version of Selenium Webdriver requiring the Selenium Webdriver version to be updated in the Maven Project (pom.xml).  Thus, it maybe desirable to disable Firefox autoupdate especially in a Continuous Integration environment.</td>
  </tr>
</table>


#### Installing Firefox Browser Driver

The Firefox browser driver is bundled with Selenium WebDriver and does not need any additional installation.

#### Known Supported Versions

On MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 (Yosemite), the following version combinations are known to work as of Monday, July 18, 2016.

<table>
  <tr>
    <td><strong>What</strong></td>
    <td><strong>Version</strong></td>
  </tr>
  <tr>
    <td><strong>Firefox Browser</strong></td>
    <td>44.0.2</td>
  </tr>
  <tr>
    <td><strong>Firefox Driver</strong></td>
    <td>Same as Selenium Webdriver Version</td>
  </tr>
  <tr>
    <td><strong>Selenium WebDriver</strong></td>
    <td>2.48.2</td>
  </tr>
</table>

#### Maven Configuration (pom.xml)
```
<pre><code><properties>
   <seleniumVersion>2.48.2</seleniumVersion>
</properties>
```

```
<dependencies>
   <dependency>
       <groupId>org.seleniumhq.selenium</groupId>
       <artifactId>selenium-firefox-driver</artifactId>
       <version>${seleniumVersion}</version>
       <scope>test</scope>
   </dependency>
</dependencies>
```
