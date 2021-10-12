Larky has ported the [PyPI Luhn Library](https://pypi.org/project/luhn/) into it's Vendor modules. 

To add the Luhn library to your code:

`load("@//vendor/luhn", luhn="luhn")`

To verify if a value is Luhn valid:

`luhn.verify('356938035643809')` returns true

To generate a Luhn checksum digit for a string of digits:

`luhn.generate('53461861341123')` returns 4

To generate the checksum digit above and append it to the string:

`luhn.append('53461861341123')` returns '534618613411234'