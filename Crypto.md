**Crypto** inside Larky implements API used in [Cryptodome](https://github.com/Legrandin/pycryptodome)

Please see Cryptodome [docs](https://pycryptodome.readthedocs.io/en/latest/src/api.html) for object and method signatures references.
No external installs are needed, use `load` notation, e.g. to use RSA in Cryptodome you would use:

```
from Crypto.PublicKey import RSA
```

and in Larky:

```
load("@vendor//Crypto/PublicKey/RSA", RSA='RSA')
```

After `@vendor//` the package structure remains the same


## Code examples

### How to get public RSA key from a private

```
load("@vendor//Crypto/PublicKey/RSA", RSA="RSA")

input_private_key = '''-----BEGIN RSA PRIVATE KEY-----.....'''
rsa_key = RSA.import_key(input_private_key)
public_key = rsa_key.publickey()
exported = public_key.export_key()
print(exported)
```


### How to generate key

```
load("@vendor//Crypto/PublicKey/RSA", RSA="RSA")

rsa_key = RSA.generate(2048)
print(rsa_key.is_private())
print(rsa_key.export_key())
```

### Supported algorithms
* AES-CTR
* AES
* DES
* 3DES
* MD5
* SHA1
* SHA512
* PBKDFv1.5