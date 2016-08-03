# Executing the GebSpock Project Template Tests

<code>mvn clean test <em>&lt;command-line-arguments&gt;</em></code>

To execute the GebSpock Project Template Tests locally, one must first download the GebSpock Project Template Project and meet the [Execution Prerequisites](https://github.com/bbayer-icfi/gebspock-project-template/wiki/Execution-Prerequisites).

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

### Specifying the Tests to Execute

By default all "context-appropriate" tests are executed; however, command line arguments can be used to specify a subset of tagged, nee annotated tests to be executed.

#### Supported Test Annotations

The GebSpock Project Template uses an extensible Annotation system to tag specific tests or test suite (class).  Tests can be annotated based on system requirements or functionality or whatever is desired like frequency/priority to be executed.  Note that a tests or test suite can have multiple annotations associated with it.

The Annotation system used is based on the Spock annotation system as described in the following blog post: [http://mrhaki.blogspot.com/2015/08/spocklight-including-or-excluding.html](http://mrhaki.blogspot.com/2015/08/spocklight-including-or-excluding.html) 

The Annotations for this project are located at **src/test/groovy/com/express/aem/annotations**.

The specific supported Annotation names and associated Annotations are defined in **src/test/groovy/com/express/aem/annotations/AnnotationsRegistry.groovy**.

#### Tests Excluded By Context And By Default

Automated tests that falsely fail because resources are unavailable in a particular environment (e.g. APIs or services) or rely on functionality that unavailable in a particular browser (e.g. JavaScript in HtmlUnit) give a false state of the System Under Test and provide no value.  There are also tests that should not be executed every time, generally because they consume significant resources.  Both these types of tests should be generally excluded based on context in which they are executed.

The GebSpock Project Template Project uses the annotation of tests and an awareness of context such as target environment and browser to exclude tests that are known to fail or known to be invalid tests in that context unless specified to be overridden by Command Line Arguments/System Properties.  This context-based exclusion is implemented in the default Spock Configuration **src/test/resources/SpockConfig.groovy**.

##### Tests Excluded By Default

In addition to GebSpock Project Template Tests being excluded by context by the default Spock Configuration, there are also annotated tests excluded by default regardless of context such as *WIP* (Work In Progress) and *OnDemand* annotated tests.

###### WIP Annotation

The WIP annotation is used to denote tests that are *In Progress*.  This tag is primarily used in the development of the automated tests and allows the test developer to execute just these tests without executing the entire test suites.  In Test Driven Development (TDD), the WIP annotation allows a developed test to be "checked in" to the code base without executing and failing until the underlying functionality verified by the test is implemented.

###### OnDemand Annotation

 The OnDemand annotation is used to denote tests that should only be run on demand and not as part of the entire test suites.  Generally these tests are executed infrequently because they consume resources.

##### Overriding Exclusion By Context and Default

`-Dspock.run.excludes.context=ignore`

There may be situations when Excluding tests by context or default is not desired (perhaps to verify that the test does fail under this condition or to examine the test fail information).  

To specify that context and default exclusion should disabled/ignored, use the `spock.run.excludes.context=ignore` command line argument  
(e.g. `-Dspock.run.excludes.context=ignore`).

#### Specifying Tests to Include

<code>-Dspock.run.includes=<em>&lt;comma-separated-list-of-annotation-names&gt;</em></code>

The inclusion mechanism in Spock can be thought of as "run only" these tests.

To specify that only the given annotated tests should be executed, use the <code>spock.run.includes=<em>&lt;comma-separated-list-of-annotation-names&gt;</em></code> command line argument  
(e.g. `-Dspock.run.includes=wip` or `-Dspock.run.includes=desktopbreakpoint,tabletbreakpoint`).

#### Specifying Tests to Exclude

<code>-Dspock.run.excludes=<em>&lt;comma-separated-list-of-annotation-names&gt;</em></code>

The exclusion mechanism in Spock can be thought of as "run all tests except for" these tests.

To specify that the given annotated tests should NOT be executed, use the <code>spock.run.excludes=<em>&lt;comma-separated-list-of-annotation-names&gt;</em></code> command line argument  
(e.g. `-Dspock.run.excludes=endtoend` or `-Dspock.run.excludes=desktopbreakpoint,tabletbreakpoint`).

#### Specifying Tests to Include and Exclude
<code>-Dspock.run.includes=<em>&lt;includes-list&gt;</em> -Dspock.run.excludes=<em>&lt;excludes-list&gt;</em></code>

Combining the GebSpock Project Template includes and excludes command line arguments can be thought of as "run only" these tests  “except for” these tests.

The GebSpock Project Template includes and excludes command line arguments can be combined to specify a very specific subset of tests.  **This is only useful for tests which have multiple annotations.**

#### The Default Spock Configuration Include/Exclude Facility Algorithm

The GebSpock Project Template include/exclude facility is based on set theory mathematics and is somewhat complex especially with context-based exclusion.  It is implemented in the Project’s default Spock Configuration at **src/test/resources/SpockConfig.groovy**.

Here is a summary of the GebSpock Project Template include/exclude facility algorithm.

1. Determine Set Of Specified Annotations To Include

    1. Get the list of annotation names to include from inclusion command line argument and convert to Set Of Specified Annotations To Include

2. Determine Set Of Annotations To Exclude

    2. Get the list of annotation names to exclude from exclusion command line argument and convert to Set Of Specified Annotations To Exclude
    3. Determine the Set Of Optional Context-Specific Annotations To Exclude
        1. If the ignore context command line argument is present, Set Of Optional Context-Specific Annotations To Exclude = *empty set*
        2. Otherwise, default and context-specific annotations are added to the Set Of Optional Context-Specific Annotations To Exclude
    4. Adjust the Set Of Optional Context-Specific Annotations To Exclude by removing any Annotations that are in the Set Of Specified Annotations To Include
    5. Set Of Annotations To Exclude = Set Of Specified Annotations To Exclude + Adjusted Set Of Optional Context-Specific Annotations To Exclude

3. If not empty, add Set Of Specified Annotations To Include to Spock Inclusion/Exclusion Facility

4. If not empty, add Set Of Annotations To Exclude to Spock Inclusion/Exclusion Facility

5. Execute Tests based on Spock Inclusion/Exclusion Facility

## Executing A Quick Smoke Test

1. <code>mvn clean test</code>
2. <code>mvn clean test -Dspock.run.includes=allexcludedfromhtmlunit -Dgeb.env=<em>&lt;browser-name&gt;</em></code>

To execute the GepSpock Project Template Automation Tests in the shortest amount of time, a combination of the fastest but limited HtmlUnit and a full-featured, JavaScript-supporting browser like Chrome, Safari, Firefox, or PhantomJS can be used.  This approach requires two executions.  The first execution runs the tests supported by HtmlUnit and the second execution runs the remaining tests in a a full-featured, JavaScript-supporting browser using the meta-annotation name `allexcludedfromhtmlunit`.  

<table>
  <tr>
    <td><strong>The <code>allexcludedfromhtmlunit</code> meta-annotation name does not include the <em>OnDemand</em> annotated tests</strong></td>
  </tr>
</table>


To execute this quick smoke test in a given target environment, add the <code>-Dspock.run.target=<em>&lt;target-environment-name&gt;</em></code> command line argument.

### Caveat

Because the HtmlUnit browser does not support JavaScript, running the GebSpock Project Template Tests using this browser will not detect any issues with unaccounted for DOM manipulation by JavaScript, thus allowing tests to pass when they should not.  However running the tests in HtmlUnit and then in a full-featured JavaScript-supporting browser may provide valuable triage information.

### Headless

1. `mvn clean test`
2. `mvn clean test -Dspock.run.includes=allexcludedfromhtmlunit -Dgeb.env=phantomjs`


To execute the quick smoke test completely headless, use the PhantomJS browser provided that it has been installed on the executing machine.