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

Foundation of the project is created with Spring boot 2.1.8 with Apache Maven build automation tool. You can execute this project as a Stand-Alone Application. 
