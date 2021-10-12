**Jose** inside Larky implements API used in [Jose](https://github.com/mpdavis/python-jose)


No external installs are needed, use `load` notation, e.g. to use JWE in Jose you would use:

```
from jose import jwe
```

and in Larky:

```
load("@vendor//jose/jwe", jwe="jwe")
```

After `@vendor//` the package structure remains the same

## Ported APIs

Larky has currently ported the following from Python Jose:

- JWE
- JWK

The following have not been ported at this time:

- JWS
- JWT

## Code examples

### JWE

```
load("@vendor//jose/jwe", jwe="jwe")

def test_encrypt_and_decrypt_jwe_with_defaults():
    key = b'b11444485bd146cc823ae1bf3fa42209'
    data = jwe.encrypt(b'533', key)
    decrypted_data = jwe.decrypt(data, key)
    asserts.eq(decrypted_data, b'533')

def test_decrypt_GCM256_AES_wrapped_key_jwe():
    jweString = b"eyJlbmMiOiJBMjU2R0NNIiwidGFnIjoiazhaNnpTNjRJclllaUNpNV9JaWY5QSIsImFsZyI6IkEyNTZHQ01LVyIsIml2IjoieW9sTk8xLVFXSVg3R1poSCJ9.knPF3qV22v0pE-N6oUzlSIoBUEjr_k3sfFyYX-XuSH8.XkADjU0P2phiynPA.cvCd.Wp5oFTRAzEIFN8pImDnhmw"
    encryptionKey = b'96a18c1acc0b48beb9b24479355b70b5'
    payload = jwe.decrypt(jweString, encryptionKey)
    asserts.assert_that(payload).is_equal_to(b'599')
```
