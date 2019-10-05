# Welcome to the address-formatter-demo wiki!

[![CircleCI](https://circleci.com/gh/aravindaw/address-formatter-demo/tree/master.svg?style=svg)](https://circleci.com/gh/aravindaw/address-formatter-demo/tree/master)

This code solution converts a string of addresses into a JSON object. The constructed JSON object will contain a separate key/value pair for street names and house numbers. 

##### example:
- Input : **_"Blaufeldweg 123B"_** <br/> 
Output : **_{"street": "Blaufeldweg", "housenumber": "123B"}_**

- Input: **_"Auf der Vogelwiese 23 b"_**<br/>
Output: **_{"street": "Auf der Vogelwiese", "housenumber": "23 b"}_**

- Input:**_"4, rue de la revolution"_**<br/>
Output: **_{"street": "rue de la revolution", "housenumber": "4"}_**

The address that can not be converted will generate an invalid address json response.

- Input:**_"Sample test data"_**<br/>
Output: **_{"given format":"Invalid"}_**

Foundation of the project is created with Spring boot 2.1.8 with Apache Maven build automation tool. You can execute this project as a Stand-Alone Application. 

Please refer to the [About solution](https://github.com/aravindaw/address-formatter-demo/wiki/About-the-solution) page to get more details about the logical solution of the project.
 
### Setup the project :
1. Open up a Terminal.
2. Navigate to {project}/address-formatter/
3. Run command ```$mvn spring-boot:run```
4. Navigate to "Address Formatter" web page [http://localhost:8080](http://localhost:8080 ) in a browser.

Please refer to the [Software Requirments](https://github.com/aravindaw/address-formatter-demo/wiki/Software-Requirements) page for system requirements. 

### Unit test cases
[Unit test cases](https://github.com/aravindaw/address-formatter-demo/wiki/Unit-test-cases) will cover three basic tasks.  It will,
1. verify the logic implemented for this project by comparing the raw address and expected results. 
2. verify that the generated result is a valid JSON object.
3. verify that the project will build without any issues.   

##### Run Unit test cases :
1. Open up a Terminal.
2. Navigate to {project}/address-formatter/
3. Run command ```$mvn test```

### Sub-project
- [UI-Test](https://github.com/aravindaw/address-formatter-demo/wiki/UI-Test)
- [UI-Test with SeleniumX](https://github.com/aravindaw/address-formatter-demo/wiki/UI-Test-with-SeleniumX)

### Continuous-integration
- [Continuous-integration with CirclCI](https://github.com/aravindaw/address-formatter-demo/wiki/Continuous-Integration)