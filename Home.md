# Introduction

This is the documentation for the GebSpock Project Template which is an extensible sample Geb Spock Graphical User Interface (GUI) automation Maven project.  The GebSpock Project Template comes preconfigured with sample tests and can be just downloaded and executed or customized to be used for one’s own project.

# Geb/Spock/Groovy Introduction Links

* Geb: [http://www.gebish.org/](http://www.gebish.org/) & [http://www.gebish.org/manual/current/](http://www.gebish.org/manual/current/)
* Spock: [http://spockframework.github.io/spock/docs/1.0/index.html](http://spockframework.github.io/spock/docs/1.0/index.html)
* Groovy (Programming Language): [http://www.groovy-lang.org/](http://www.groovy-lang.org/)
* Navigator Object: [http://www.gebish.org/manual/current/api/geb/navigator/Navigator.html](http://www.gebish.org/manual/current/api/geb/navigator/Navigator.html) 

# Assumptions

It is assumed that the user is somewhat familiar with…

* Geb
* Spock
* Groovy
* Maven
* Git
* Automated GUI tests

# Features

The extensible and customizable GebSpock Project Template provides many of the features needed in GUI automation testing including…

* Support for tests as specifications
* Support for multiple browsers including headless
* Support for *tagged* tests for executing specific sets of tests
* Support for multiple target environments including different base and relative URLs

## Tests As Specifications

Geb and Spock combined with the metaprogramming ability of the underlying Groovy language provide the ability to write automated tests in near Natural Language.  This allows the automated tests to serve as executing documentation and specification for the System Under Test.  Since Spock can also serve as the test framework for integration and unit tests, it can be a "full-stack" test framework and provide ubiquitous and complete specification of the System Under Test at all levels.  Thus Spock can be combined with Geb to practice Acceptance Test Driven Development and Test Driven Development.

## Multiple Browsers

The GebSpock Project Template is based on Geb which is based on Selenium WebDriver which supports multiple browsers as well as browser/platform grids using Selenium Grid or cloud-based services such as BrowserStack and Sauce Labs.

By default, GebSpock Project Template is configured to support the following Browsers:

* HtmlUnit
    * Project default
    * Headless
    * Does not require browser or browser driver installation (native support with Selenium WebDriver)
    * Does not support viewport sizing or JavaScript

* Firefox
    * Requires Firefox browser installation on executing machine
    * Does not browser driver installation (native support with Selenium WebDriver)

* Chrome
    * Requires Chrome browser installation on executing machine
    * Requires ChromeDriver Chrome browser driver installation on executing machine

* PhantomJS
    * Headless
    * Requires PhantomJS browser installation on executing machine
    * Requires a PhantomJS browser driver installation on executing machine

* Safari (Mac OS X Only)
    * Requires Safari browser installation on executing machine
    * Requires a SafariDriver browser driver installation on executing machine

## Annotated (Tagged) Tests

The GebSpock Project Template provides an extensible facility to tag or annotate tests so that a specifiable set of tests can be executed.  This facility also provides an extensible ability to by default exclude specific annotated tests based on context so that tests that fail or are not valid in a given context are not executed (i.e. functionality that is not supported by a given browser or environment).  

By default, the GebSpock Project Template provides several ready-to-use annotations.

## Multiple Target Environments

The GebSpock Project Template provides an extensible ability to configure and specify execution of the automated tests against different target environments.  This includes the ability to specify different base and relative URLs for the different target environments.  There is also the ability to associate unique attributes for a given relative URL.

# Getting Started

The GebSpock Project Template comes preconfigured with sample executing tests and can be simply downloaded or cloned from the remote repository and executed.  It can also be downloaded and customized to be used for one’s own specific GUI automation project.

## Downloading and Executing

The GebSpock Project Template is configured with the headless HtmlUnit as the default browser.  SInce HtmlUnit is bundled into Selenium Webdriver, no additional installation is required.  To see the sample tests execute in a browser, the Firefox browser can be specified if it is installed on the executing machine.

### Cloning The GebSpock Project Template Repository

    git clone https://github.com/bbayer-icfi/gebspock-project-template.git

To clone the GebSpock Project Template to create a local copy, follow the instructions at [https://help.github.com/articles/cloning-a-repository/](https://help.github.com/articles/cloning-a-repository/) using the clone URL [https://github.com/bbayer-icfi/gebspock-project-template.git](https://github.com/bbayer-icfi/gebspock-project-template.git).

### Executing The GebSpock Project Sample Tests

     mvn clean test

To execute the sample tests included in the GebSpock Project Template using the default headless HtmlUnit browser:

1. Open a terminal window
2. Change directory to the local copy of the GebSpock Project Template 
3. Type `mvn clean test` 

If the Firefox browser is installed on the local machine…

1. Open a terminal window
2. Change directory to the local copy of the GebSpock Project Template 
3. Type `mvn clean test -Dgeb.env=firefox`

To execute the sample tests in other preconfigured browsers, follow the instructions for that browser in the __Installing Browsers And Drivers__ section of [Execution Prerequisites](https://github.com/bbayer-icfi/gebspock-project-template/wiki/Execution-Prerequisites).

# Project Repository

`https://github.com/bbayer-icfi/gebspock-project-template`

The GebSpock Project Template source code is an independent, self-contained Maven project located in a public git repository at [https://github.com/bbayer-icfi/gebspock-project-template](https://github.com/bbayer-icfi/gebspock-project-template).

This project is designed and implemented as a standalone, self-contained project but can be moved into another project, for instance in the system under test’s project.

