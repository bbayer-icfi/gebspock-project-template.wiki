# Executing the GebSpock Project Template Tests

<code>mvn clean test <em>&lt;command-line-arguments&gt;</em></code>

To execute the GebSpock Project Template Tests locally, one must first download the GebSpock Project Template Project and meet the Execution Prerequisites.

To Execute the GebSpock Project Template Tests locally…

1. Change directory to the GebSpock Project Template directory  
(e.g. `$ cd gebspock-project-template`)
2. Execute the mvn clean test command with desired arguments  
(e.g. `$ mvn clean test -Dgeb.env=firefox -Dspock.run.target=production -Dspock.run.includes=endtoend`)

## Automated Test Arguments

The GebSpock Project Template uses command line arguments to set the corresponding system property and control behaviors such as which browser to use, against which target environment to run the tests, and which tests to run.  When specifying these arguments on the command line in a Unix-type environment, the argument must be preceded by  `-D`  
(e.g. `$ mvn clean test -Dgeb.env=safari`).

### Specifying the Browser

<code>-Dgeb.env=<em>&lt;browser-name&gt;</em></code>


To specify the desired browser for the QA Automation Test execution, use the <code>geb.env=<em>&lt;browser-name&gt;</em></code> command line argument  
(e.g. `-Dgeb.env=chrome`).

#### Supported Browsers

The specific browsers supported on a local installation of the GebSpock Project Template is a function of the following factors:

* Selenium WebBrowser Drivers Configured in the Maven Project (**pom.xml**)
* Browser  names configured in the Geb Configuration (generally **src/test/resources/GebConfig.groovy**)
* Browser Drivers installed locally on the executing machine
* Browsers supported and installed locally on the executing machine

Note that by default, the HtmlUnit and Firefox browser drivers are bundled as part of Selenium WebDriver and do not need additional local installation.

<table>
  <tr>
    <td><strong>DEFAULT:</strong> The default browser is HtmlUnit (e.g. <code>$ mvn clean test</code>)</td>
  </tr>
</table>

### Specifying the Target Environment

<code>-Dspock.run.target=<em>&lt;target-environment-name&gt;</em></code>

To specify the desired target environment for the QA Automation Test execution, use the <code>spock.run.target=<em>&lt;target-environment-name&gt;</em></code> command line argument  
(e.g. `-Dspock.run.target=qa`).

#### Supported Target Environments

The specific supported target environments (names and associated Base URLs) are defined in **src/test/groovy/com/express/aem/targetpages/TargetPages.groovy**.

<table>
  <tr>
    <td><strong>DEFAULT:</strong> The default target environment is "dev" (e.g. <code>$ mvn clean test</code>)</td>
  </tr>
</table>
