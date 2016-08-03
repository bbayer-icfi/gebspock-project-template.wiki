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

### Installing Chrome

#### Installing Chrome Browser

The Chrome browser can be downloaded from [https://www.google.com/chrome/browser/](https://www.google.com/chrome/browser/).  

#### Installing Chrome Browser Driver

To install the latest version of the Chrome Browser Driver ChromeDriver, one could use a package manager such as homebrew on Mac OS X (e.g. $ brew install chromedriver).

ChromeDriver can be downloaded from [https://sites.google.com/a/chromium.org/chromedriver/downloads](https://sites.google.com/a/chromium.org/chromedriver/downloads). The ChromeDriver executable must be in the local machine's executable path.

#### Known Supported Versions

On MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 (Yosemite), the following version combinations are known to work as of Monday, July 18, 2016.

<table>
  <tr>
    <td><strong>What</strong></td>
    <td><strong>Version</strong></td>
  </tr>
  <tr>
    <td><strong>Chrome Browser</strong></td>
    <td>51.0.2704.106 (64-bit) (latest)</td>
  </tr>
  <tr>
    <td><strong>Chrome Driver</strong></td>
    <td>2.21.371459</td>
  </tr>
  <tr>
    <td><strong>Selenium WebDriver</strong></td>
    <td>2.48.2</td>
  </tr>
</table>


#### Maven Configuration (pom.xml)
```
<properties>
   <seleniumVersion>2.48.2</seleniumVersion>
</properties>
```

```
<dependencies>
   <dependency>
       <groupId>org.seleniumhq.selenium</groupId>
       <artifactId>selenium-chrome-driver</artifactId>
       <version>${seleniumVersion}</version>
       <scope>test</scope>
   </dependency>
</dependencies>
```

### Installing Safari

#### Installing Safari Browser

As of Safari 6, the Safari Browser is bundled with OS X and is only available on Mac OS X is is not available as a separate download.

#### Installing Safari Browser Driver

Officially, the Safari Browser Driver should be downloaded from an Apple Developer account as source code and compiled using XCode.  However, there are some blog posts describing how to download and install pre-compiled versions.  The instructions from the following blog post were used and have been found to work on MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 [http://elementalselenium.com/tips/69-safari](http://elementalselenium.com/tips/69-safari). 

#### Known Supported Versions

On MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 (Yosemite), the following version combinations are known to work as of Monday, July 18, 2016.

<table>
  <tr>
    <td><strong>What</strong></td>
    <td><strong>Version</strong></td>
  </tr>
  <tr>
    <td><strong>Safari Browser</strong></td>
    <td>Version 9.1.1 (10601.6.17)</td>
  </tr>
  <tr>
    <td><strong>Safari Driver</strong></td>
    <td>2.48.0</td>
  </tr>
  <tr>
    <td><strong>Selenium WebDriver</strong></td>
    <td>2.48.2</td>
  </tr>
</table>


#### Maven Configuration (pom.xml)
```
<properties>
   <seleniumVersion>2.48.2</seleniumVersion>
   <safaridriverVersion>2.48.0</safaridriverVersion>
</properties>
```

```
<dependencies>
   <dependency>
       <groupId>org.seleniumhq.selenium</groupId>
       <artifactId>selenium-safari-driver</artifactId>
       <version>${safaridriverVersion}</version>
       <scope>test</scope>
   </dependency>
</dependencies>
```

<table>
  <tr>
    <td><strong>NOTE:</strong> In the example pom shown above, the <code>selenium-safari-driver</code> version is using the <code>safaridriverVersion</code> version because this Safari Driver is version 2.48.0.  Unable to find a prebuilt SafariDriver for 2.48.2</td>
  </tr>
</table>


### Installing PhantomJS

PhantomJS is a full-featured (supports JavaScript), WebKit-based, headless Browser useful for Continuous Integration servers where a display is not available.  For more information on PhantomJS, see [http://phantomjs.org/](http://phantomjs.org/). 

#### Installing PhantomJS Browser

To install the latest version of the PhantomJS Browser, one could use a package manager such as homebrew on Mac OS X (e.g. $ brew install phantomjs).  PhantomJS can be downloaded from [http://phantomjs.org/download.html](http://phantomjs.org/download.html).  The PhantomJS executable must be in the local machine's executable path.

For a recipes on autoloading PhantomJS, consult the following blog post: [https://dzone.com/articles/autoloading-phantomjs-geb](https://dzone.com/articles/autoloading-phantomjs-geb).  This eliminates the issue of having PhantomJS already installed and in the Path on the machine executing the tests.

#### Installing PhantomJS Browser Driver GhostDriver

The PhantomJS Browser Driver is GhostDriver.  GhostDriver does not need to be installed as it is a pure JavaScript implementation of the WebDriver Wire Protocol for PhantomJS.  For more information on PhantomJS and GhostDriver, see [http://www.assertselenium.com/headless-testing/getting-started-with-ghostdriver-phantomjs/](http://www.assertselenium.com/headless-testing/getting-started-with-ghostdriver-phantomjs/). 

#### Known Supported Versions

On MacBook Pro (Retina, 15-inch, Mid 2014) running OS X 10.10.5 (Yosemite), the following version combinations are known to work as of Monday, July 18, 2016.

<table>
  <tr>
    <td><strong>What</strong></td>
    <td><strong>Version</strong></td>
  </tr>
  <tr>
    <td><strong>PhantomJS Browser</strong></td>
    <td>2.1.1</td>
  </tr>
  <tr>
    <td><strong>Selenium Remote Driver</strong></td>
    <td>Same as Selenium Webdriver Version</td>
  </tr>
  <tr>
    <td><strong>Selenium WebDriver</strong></td>
    <td>2.48.2</td>
  </tr>
</table>


#### Maven Configuration (pom.xml)
```
<properties>
   <seleniumVersion>2.48.2</seleniumVersion>
   <phantomjsdriverVersion>1.2.1</phantomjsdriverVersion>
</properties>
```

```
<dependencies>
   <dependency>
       <groupId>org.seleniumhq.selenium</groupId>
       <artifactId>selenium-remote-driver</artifactId>
       <version>${seleniumVersion}</version>
       <scope>test</scope>
   </dependency>
   <dependency>
       <groupId>com.codeborne</groupId>
       <artifactId>phantomjsdriver</artifactId>
       <version>${phantomjsdriverVersion}</version>
       <scope>test</scope>
   </dependency>
</dependencies>
```

<table>
  <tr>
    <td><strong>NOTE:</strong> The official Maven GroupID for this later (latest at the time) version of PhantomJS did not work, thus this fixed forked version <code>&lt;groupId&gt;com.codeborne&lt;/groupId&gt;</code> was used</td>
  </tr>
</table>