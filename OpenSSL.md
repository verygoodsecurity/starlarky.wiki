Larky support for OpenSSL functionality is based in [pyOpenSSL](https://www.pyopenssl.org/en/stable/) lib. 
Please see documentation for a more detailed method breakdown.

_Note:_ At the moment pyOpenSSL functinality is limited to X509 support. 


To know how to use X509 certificates with Larky, see example:
```
load("@vendor//OpenSSL/crypto", crypto="crypto")

k = crypto.load_privatekey(crypto.FILETYPE_PEM, new_private_key_pem, None)
cert = crypto.X509();
cert.get_subject().C = "US"
cert.get_subject().ST = "VIRGINIA"
cert.get_subject().L = "RICHMOND"
cert.get_subject().O = "VERY GOOD SECURITY"
cert.get_subject().OU = "VERY GOOD SECURITY"
cert.get_subject().CN = "www.verygoodsecurity.com"
cert.get_subject().emailAddress = "donotspam@example.com"
cert.gmtime_adj_notBefore(0)
cert.gmtime_adj_notAfter(2*365*24*60*60)
cert.set_issuer(cert.get_subject())
cert.set_pubkey(k)
cert.sign(k, "sha256")
print(crypto.dump_certificate(crypto.FILETYPE_PEM, cert))
```