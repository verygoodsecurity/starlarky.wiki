## Migrate python to Starlarky

For Starlarky we try to implement vision - "if it works in python it can be run in Starlarky"
Let's say you have a functionality that you want to implement. It uses base64 and AES functionality.

Example:

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
import base64
import json

KEY = "yC/F2oFzd4BD9Mk0/yDtiZz0lnPAhIiAZ7FyOuPGiAM="
IV = "ffyVg4DduBs1OzCA489fSQ=="
PAYLOAD = '{"username":"Jenny", "password":"cool-password", "phone":"8675309"}'
key_bytes = base64.b64decode(KEY)
iv_bytes = base64.b64decode(IV)
cipher = AES.new(key_bytes, AES.MODE_CBC, iv_bytes)
ciphertext = cipher.encrypt(pad(str.encode(PAYLOAD), AES.block_size))
ciphertext_string = base64.b64encode(ciphertext).decode("utf-8")
expected_payload_string = "5ydlzA2VQiJdkgX8v8QIX1zi87t3aCs/o4J36nJAlt75S3RolE0r5QeCHF6e5sn9gtU0oODPyAeGx/Njwk5f5/uVZ4pXSJs0I6M2G4VNAqI="
assert ciphertext_string == expected_payload_string
```

For script migration we use [py2star tool](https://github.com/mahmoudimus/py2star/)
_Note:_  py2star tool is constantly improving and is a subject of constant changings. We are trying our best to cover majority of tests.
To install py2star

```bash
python -m venv venv
. ./venv/bin/activate
# you can also use pyenv

python -m pip install git+https://github.com/mahmoudimus/py2star.git@main#egg=py2star
```

Run Larkifu action:

```bash
# assume python 3.8 is used
python ./venv/lib/python3.8/site-packages/py2star/cli.py larkify AES_base64.py >! AES_base64.star
```

For script to work in Starlarky it would need to have additional changes:

```python
load("@vendor//asserts", "asserts")
load("@vendor//Crypto/Cipher/AES", AES="AES")
load("@vendor//Crypto/Util/Padding", pad="pad", unpad="unpad")
load("@stdlib//binascii", binascii="binascii")
load("@stdlib//json", "json")

KEY = "yC/F2oFzd4BD9Mk0/yDtiZz0lnPAhIiAZ7FyOuPGiAM="
IV = "ffyVg4DduBs1OzCA489fSQ=="
PAYLOAD = '{"username":"Jenny", "password":"cool-password", "phone":"8675309"}'
key_bytes = binascii.a2b_base64(KEY)
iv_bytes = binascii.a2b_base64(IV)
cipher = AES.new(key_bytes, AES.MODE_CBC, iv_bytes)
ciphertext = cipher.encrypt(pad(bytes(PAYLOAD, encoding='utf-8'), AES.block_size))
ciphertext_string = binascii.b2a_base64(ciphertext).decode("utf-8")
expected_payload_string = "5ydlzA2VQiJdkgX8v8QIX1zi87t3aCs/o4J36nJAlt75S3RolE0r5QeCHF6e5sn9gtU0oODPyAeGx/Njwk5f5/uVZ4pXSJs0I6M2G4VNAqI="
asserts.assert_that(ciphertext_string.strip()).is_equal_to(expected_payload_string.strip())
```