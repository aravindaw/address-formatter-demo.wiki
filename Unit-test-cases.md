Unit test cases will cover the following basic test scenarios:
- Verify that the logic implemented for this project by comparing the raw address and expected results.
- Verify that the invalid type addresses are not crashing the system and generate the invalid error message in JSON format.
- Verify that the generated result is a valid JSON object.
- Verify that the project will build without any issues. 

## Test cases

#### 1. ApplicationTests
- Run system main page test to check whether the system is running well.

#### 2. AddressTypeTests
- Winterallee 3
- Musterstrasse 45
- Blaufeldweg 123B
- Am Bächle 23
- Auf der Vogelwiese 23 b
- 4, rue de la revolution
- 200 Broadway Av
- Calle Aduana, 29
- Calle 39 No 1540
- Number 8, somapah av
- #8, somapah av
- `# 8, somapah av`

#### 3.InvalidAddressTypeTests
- Test Address
- Sample invalid address 45 46
- InvalidAddress

#### 4.jsonFormatValidator
