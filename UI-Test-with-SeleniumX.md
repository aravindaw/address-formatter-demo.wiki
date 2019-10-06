[UI-Test with SeleniumX](https://github.com/aravindaw/address-formatter-demo/tree/master/ui-test-with-seleniumx) is a SELENIUMX BASED sub-project developed to test UI functionalities of Address-formatter tool. 

#### Configuration
There is no configuration required to do with SeleniumX. You can change the browser, browser size or even the OS type for each and every test case at `@DriverSetting`. 

#### SeleniumX parent class types
- **TestCase** <br>
TestCase needs to be extended in to your test case. You can use `@DriverSettings`, `@PreTest`, `@Precondition`, `@Script` in your test case class(usage explained below).

- **Script**<br>
You should implement the logic of the Test case here. At the logic/Script class you need to extend Script class.

- **Page**<br>
You need to use the Page Object Model with SeleniumX. Page object class should be extended by the Page class.

#### SeleniumX annotation types
- `@DriverSettings` <br>
User can set Webdriver configuration by this annotation.

- `@PreTest`<br>
If the user needs to run a previous test case before the current test case he can user `@PreTest`. You can mention a list of Test cases run before the current test via `@PreTest`.

- `@Precondition` <br>
Users can create precondition script and it can be used to run before the current test case. This annotation differs from `@PreTest` because this does not have a test case file but only a script file. You can pass Script class parameters via the `@precondition` annotation.

- `@Script` <br>
Logic Script class can be pointed from this annotation. Test case can only have one logic script. But by putting an annotation we provide more flexibility to point any scripts without initiating the script class. 

- `@Page` <br>
The tester can point the Page Object Model class by `@Page` annotation. This is a Script class annotation.

#### Capture screenshots
SeleniumX has an inbuild listener to take screenshots when there is a test case failure. You can find the screenshots inside the FailedSnapshots folder generated after a failure.     

## Test cases
#### 01. HappyFlowTestScenario
This test case will access the Address-Formatter front page and run a happy flow test case.

#### 02. BadFlowTestScenario
In this test case, we test bad flow test scenarios with invalid address types.
 
#### 03. FailingTestScenario
This test case is a special scenario that the system would not handle the exception and return a 500 error page. I kept this test case to demonstrate a failure scenario and how does the seleniumX handle it. At this point, SeleniumX will take a screenshot and share it in _{projects}/ui-test-with-seleniumx/FailedSnapshots_ folder.
