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

### How to do AES

```python
load("@stdlib//base64", "base64")
load("@vendor//Crypto/Cipher/AES", AES="AES")
load("@vendor//Crypto/Util/Padding", pad="pad")
load("@vendor//asserts","asserts")

def Test_AES_cbc_128_pkcs7():
    iv  = b("0000000000000000")
    cipher = AES.new(b("testtesttesttest"), AES.MODE_CBC, iv)
    pt = pad(b("1234123412341234"), 16)
    ct = cipher.encrypt(pt)
    asserts.eq(base64.b64encode(ct), b('CcP0yurcHgtVlLlSxNjqzRoJmTdtEo9dac49kXDGHOQ='))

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

### How to do hashing

```python
load("@stdlib//builtins", builtins="builtins")
load("@vendor//asserts", "asserts")
load("@vendor//Crypto/Hash/MD5", MD5="MD5")
load("@vendor//Crypto/Hash/SHA1", SHA1="SHA1")
load("@vendor//Crypto/Hash/SHA256", SHA256="SHA256")
load("@vendor//Crypto/Hash/SHA512", SHA512="SHA512")
load("@vendor//Crypto/Hash/SHA3_256", SHA3_256="SHA3_256")
load("@vendor//Crypto/Util/py3compat", tobytes="tobytes")

eq = asserts.eq

# MD5:
    h = MD5.new()
    h.update(tobytes("hello"))
    print(h.hexdigest())
# '5d41402abc4b2a76b9719d911017c592'

# SHA1:
    h = SHA1.new()
    h.update(tobytes("hello"))
    print(h.hexdigest())
# 'aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d'

# SHA512:
    h = SHA512.new()
    h.update(tobytes("hello"))
    eq(h.hexdigest())
# '9b71d224bd62f3785d96d46ad3ea3d73319bfbc2890caadae2dff72519673ca72323c3d99ba5c11d7c7acc6e14b8c5da0c4663475c2e5c3adef46f73bcdec043'
    
    h = SHA512.new(tobytes('testtest'), truncate="256")
    print(h.hexdigest())
# '14f314274868f80ab1fe84e219c7a0e30e5645593509dc67b50edd2a59d0500d'

    h = SHA512.new(tobytes('testtest'), truncate="224")
    eq(h.hexdigest())
# '353f2beed3409bae708d05b8c33dc4b01ce1723194b215f9b0f2f40e'

# SHA3_256:
    h = SHA3_256.new()
    h.update(tobytes("Some data"))
    print(h.hexdigest())
# '86b8648658d163a47203c7101c327eb8434d741aa4b14b1b3ff9c08ba723bcd1'

    # update_after_digest is false by default, call update() after hexdigest() will throw TypeError
    asserts.assert_fails(lambda : h.update(tobytes("new text")), ".*?TypeError")

    asserts.assert_fails(lambda : SHA3_256.new(data='test', invalid_key='key'), ".*?TypeError")

    # when update_after_digest is True, call update() after hexdigest() will not throw error
    h = SHA3_256.new(tobytes("Some data"), update_after_digest=True)
    h.hexdigest()
    h.update(tobytes("new text"))
```

## Supported algorithms
* [HMAC](https://www.pycryptodome.org/en/latest/src/hash/hmac.html)
* AES-CTR
* AES
* DES
* 3DES
* [MD5](https://pycryptodome.readthedocs.io/en/latest/src/hash/md5.html)
* [SHA1](https://pycryptodome.readthedocs.io/en/latest/src/hash/sha1.html)
* [SHA256](https://pycryptodome.readthedocs.io/en/latest/src/hash/sha256.html)
* [SHA512](https://pycryptodome.readthedocs.io/en/latest/src/hash/sha512.html)
* [SHA3-256](https://pycryptodome.readthedocs.io/en/latest/src/hash/sha3_256.html)
* PBKDFv1.5