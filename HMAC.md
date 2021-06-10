Larky support for HMAC functionality is based in [pycryptodome HMAC](https://www.pycryptodome.org/en/latest/src/hash/hmac.html) lib. Please see documentation for a more detailed method breakdown.


For how to use, see examples below:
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