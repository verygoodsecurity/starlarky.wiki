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

### How to create HMAC

```python
load("@vendor//Crypto/Hash/HMAC", HMAC="HMAC")
load("@vendor//Crypto/Hash/SHA256", SHA256="SHA256")

print("Default hmac-md5: ", HMAC.new(b("Swordfish"), b("hello")).hexdigest())
#>>> '81a0430b04a8095d5482ec03706f3faa'

print("hmac-sha256", HMAC.new(b("Swordfish"), b("hello"), digestmod=SHA256).hexdigest())
#>>> '4711f1ab6eec04c80df9a24f01d2e4bd33564af6b128a0ffaf967b06547e268a'

hmac = HMAC.new(b("secret"), b("hello"))
hmac.hexverify('bade63863c61ed0b3165806ecd6acefc')

hmac = HMAC.new(b("1234secret"), b("test"))
hmac.update(b("999"))
print(hmac.hexdigest())
#>>> 'c7d49ccaae072a775cd168659c52698f'

```
## Supported algorithms
* [HMAC](https://www.pycryptodome.org/en/latest/src/hash/hmac.html)
* AES-CTR
* AES
* DES
* 3DES
* MD5
* SHA1
* SHA256
* SHA512
* PBKDFv1.5