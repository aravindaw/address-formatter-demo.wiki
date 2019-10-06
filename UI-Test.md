[UI-Test](https://github.com/aravindaw/address-formatter-demo/tree/master/ui-test) sub-project was developed to test UI functionalities of Address-formatter tool. This is a selenium based project and it covers several types of test scenarios including a data-driven approach test scenario. 

#### Configure the Webdriver path and Webdriver type
This project requires a Webdriver to run the test cases. The tester can configure the Webdriver absolute path in `_{projects}/ui-test/src/main/resources/config.properties_`. The default supported browser will be Chrome driver. 

If you need to run test cases in a different Webdriver as an example Firefox or IE you can configure the Webdriver path accordingly in `_{projects}/ui-test/src/main/resources/config.properties_` and change the `_{demo}/ui-test/src/main/java/com/aravinda/app/testPlan/TestSuite.xml_` and change the value parameter in `<parameter name="browser" value="chrome"/>` tag. You can change it to "chrome", "firefox" or "ie".

## Test cases
#### 01. TC_01_AccessAddressFormatterPage
This test case will access the Address-Formatter front page and also it is acting as the Precondition for the other test cases.

#### 02. TC_02_FormatAnAddress
Sample test case to test the system functionality.

#### 03. TC_03_ResetAddressField
Sample test case to test the Reset button functionality.

#### 04. TC_04_InvalidAddressFormat
In this test case we test invalid address types such as; 
- "Test Address"
- "Sample invalid address 45 46"
- "InvalidAddress"
- "#"

#### 05. TC_05_TestListOfAddresses
Same as _TC_02_FormatAnAddress_ test case but validate/format list of addresses.
- "Winterallee 3"
- "Musterstrasse 45"
- "Blaufeldweg 123B" 
- "Am Bächle 23"
- "Auf der Vogelwiese 23 b"
- "4, rue de la revolution"
- "200 Broadway Av"
- "Calle Aduana, 29"
- "Calle 39 No 1540"

#### 06. TC_06_InvalidAddressFormat_IntOnly
Same as TC_04_InvalidAddressFormat test case, but this will throw an error and the system will crash. Reported in [issue page](https://github.com/aravindaw/address-formatter-demo/issues) as an [issue](https://github.com/aravindaw/address-formatter-demo/issues/1#issue-502962293). 

#### 07. TC_07_TestDataFromXL
Test case TC_07_TestDataFromXL demonstrates the Data-Driven test approach and the tester can upload test data as xlsx format. Tester can define the absolute file path in {projects}/ui-test/src/main/resources/config.properties file.