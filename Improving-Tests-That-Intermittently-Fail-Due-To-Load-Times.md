# Improving Tests That Intermittently Fail Due To Load Times

GUI automation tests that work in lower environments such as development and local will often intermittently fail in higher environments where there are more prerequisite JavaScript libraries and other elements added to the page slowing the load time of elements under test.  The default global Selenium wait timeout could be increased, but this is generally not desirable as it will slow the overall test suite execution time when there are failures.  A recommended approach is to add selective waits to tests that are known to suffer intermittent failures due to slow load times.  This is the approach taken in GebSpock Project Template.

## Generic Wait Methods in MetaGebReportingSpec

The MetaGebReportingSpec class is the base GebReportingSpec for GebSpock Project Template Geb tests.  It is primarily used for metaprogramming to make the tests more readable but it also includes some wait (global) methods.  The two most likely areas for intermittent test failures due to load are…

1. When an element must be present 
2. When an element must be displayed

Note that global methods are used instead of metaprogramming extensions (closures) because during timeout failure the error reporting is a bit more clear particularly the wait method name in the stack trace.

### Waiting For Element To Be (Not) Present 

`mustBePresentEventually(element, timeout)`  
`mustNotBePresentEventually(element, timeout)`

#### mustBePresentEventually Method

The `mustBePresentEventually` method takes two arguments, the Geb content `element` to be present and the `timeout` value in seconds.  If the element becomes present within the timeout period, `element` is returned.  Otherwise, an exception is thrown.

#### mustNotBePresentEventually Method

The `mustNotBePresentEventually` method takes two arguments, the Geb content `element` to be not present and the `timeout` value in seconds.  If the element becomes not present within the timeout period, `true` is returned.  Otherwise, an exception is thrown.

### Waiting For Element(s) To Be (Not) Displayed 

`mustBeDisplayedEventually(element, timeout)`  
`mustBeHiddenEventually(element, timeout)`  
`eachMustBeDisplayedEventually(elements, timeout)`


#### mustBeDisplayedEventually Method

The `mustBeDisplayedEventually` method takes two arguments, the Geb content `element` to be displayed and the `timeout` value in seconds.  If the element becomes displayed within the timeout period, `element` is returned.  Otherwise, an exception is thrown.

#### mustBeHiddenEventually Method

The `mustBeHiddenEventually` method takes two arguments, the Geb content `element` to be hidden (not displayed) and the `timeout` value in seconds.  If the element becomes hidden within the timeout period, `true` is returned.  Otherwise, an exception is thrown.

#### eachMustBeDisplayedEventually Method

The `eachMustBeDisplayedEventually` method has the same behavior as the `mustBeDisplayedEventually` method except all `elements` must be displayed within the timeout period.  Otherwise, an exception is thrown.

## Recipe For Adding Waits

The following is a recipe for adding waits to GebSpock Project Template structure tests where the test is verifying the presence and display of an expected element (here we are also verifying that there is only one of the elements on the page):

```
def "There must be a single displayed thing on a page" () {
    given:
    Navigate to the page and verify loaded if needed

    when:
    final theThing = mustBePresentEventually(content-for-thing-element, timeout-for-thing)

    then:
    theThing.isOnlyOne()

    and:
    mustBeDisplayedEventually(theThing, timeout-for-thing-display)
}
```

This approach of waiting for elements to be present and displayed using these Methods can also be extended to behavior tests.

<table>
  <tr>
    <td><strong>Elements such as buttons or links must be present and displayed before the element can be clicked</strong></td>
  </tr>
</table>


