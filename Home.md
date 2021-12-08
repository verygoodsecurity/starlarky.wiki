Welcome to Starlarky language definition

_Note:_ Public Starlarky use is experimental and is a subject to change. We working on bringing you better developer experience. As of now, a lot in Starlarky would be trail and error scenario

## How to use Larky

* [Difference with python](https://github.com/verygoodsecurity/starlarky/wiki/Difference-with-python)
* [Migrate python to Starlarky](https://github.com/verygoodsecurity/starlarky/wiki/Migrate-python-to-Starlarky)

## Data type

* [JSON](https://github.com/verygoodsecurity/starlarky/wiki/Json)

## Vendor

Vendor support implies Larky implentation of common used python libraries.
That mean that for method, signature, import, etc references libraries documentation can be used.
All vendor imports have import with following template - `load("@vendor//...", ...)`

* [Crypto](https://github.com/verygoodsecurity/starlarky/wiki/Crypto)
* [Jose](https://pypi.org/project/python-jose/)
* [Luhn](https://github.com/verygoodsecurity/starlarky/wiki/Luhn)
* [OpenSSL](https://github.com/verygoodsecurity/starlarky/wiki/OpenSSL)
* [URL parsing](https://github.com/verygoodsecurity/starlarky/wiki/URL-Parse)
* [XML/Xpath](https://github.com/verygoodsecurity/starlarky/wiki/XML-XPath)

## Can I just develop in Python?

Yes, in fact, this is the recommended workflow. **It is considered a bug if your python development experience is not consistent with the Larky environment. ** 

Please file an issue [https://github.com/verygoodsecurity/starlarky/issues](https://github.com/verygoodsecurity/starlarky/issues) if this is not the case!

### pip

The equivalent `requirements.txt`:

```txt
pycryptodome==3.10.1
lxml==4.5.2
defusedxml==0.7.1
cryptography==35.0.0
pyiso8583==2.1.0
python-jose[cryptography]
option==1.0.3
future==0.18.2
six==1.16.0
assertpy==1.1
xmlsig==0.1.7
multidict==5.2.0
jsonpath-ng==1.5.3
luhn==0.2.0
```

[Up to date list](https://gist.github.com/mahmoudimus/ed02cd40018116b4436319649860c30d)

### Poetry

The equivalent `pyproject.toml`:

```toml
[tool.poetry]
name = "locallarky"
version = "0.1.0"
description = ""

[tool.poetry.dependencies]
python = "^3.8"
pycryptodome = "3.10.1"
lxml = "4.5.2"
defusedxml = "0.7.1"
cryptography = "35.0.0"
pyiso8583 = "2.1.0"
python-jose = {extras = ["cryptography"], version = "^3.3.0"}
option = "1.0.3"
future = "0.18.2"
six = "1.16.0"
assertpy = "1.1"
xmlsig = "0.1.7"
multidict = "5.2.0"
jsonpath-ng = "1.5.3"
luhn = "0.2.0"

[tool.poetry.dev-dependencies]

[build-system]
requires = ["poetry-core>=1.0.0"]
build-backend = "poetry.core.masonry.api"
```

[You can find a Larky-like repl @ https://replit.com/@mahmoudimus/LocalLarkyDevelopmentRuntime](https://replit.com/@mahmoudimus/LocalLarkyDevelopmentRuntime)