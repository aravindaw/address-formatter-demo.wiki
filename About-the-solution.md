## About the solution

This simple project will provide the capability of converting any valid address type into a JSON format. Different people can put their addresses in different formats. for example _"Vogeliusweg 25"_ can input as following orders
- Vogeliusweg 25
- 25 Vogeliusweg
- Vogeliusweg #25
- Vogeliusweg, 25

Or there can be different types of addresses.
- "Blaufeldweg 123B"
- "Auf der Vogelwiese 23 b"
- "4, rue de la revolution"

The solution will validate all these types of formats and converted them as a JSON string. The address that can not be validated will provide an error message also in JSON format. <br>
- _{"given format":"Invalid"}_

When trying to implement this kind of advance scenarios there may need to use some complex logic to avoid system exception and identify the string chunks and integer chunks with or without special characters and bonded alphabetic characters with the integer chunk.   