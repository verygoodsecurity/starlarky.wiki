# Importing the Code

```
load("@vendor//MasterCard/oauth1", OAuth="OAuth", OAuthParameters="OAuthParameters",
    authenticationutils="authenticationutils", util="coreutils")
```

## Caveats to be aware of and key differences

This library is a ported version of the [MasterCard oauth1-signer-python](https://github.com/Mastercard/oauth1-signer-python) library. Functionality centered around the python `requests` module were not ported as this is not available in Larky. Additionally, all functions that require a timestamp have an added function argument for the timestamp, since Larky does not have access to the system clock nor access to any `time` APIs. 


### Load Signing Key

```
signing_key_pem = <Private Key PEM>
signing_key = authenticationutils.load_signing_key(signing_key_pem)
```

### Build a base string

```
signing_key = authenticationutils.load_signing_key(_signing_key)
body = "<BODY>"
url = "<URL>"
method = "POST"
oauth_parameters = OAuthParameters()
oauth_parameters.set_oauth_consumer_key("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")
oauth_parameters.set_oauth_nonce(util.get_nonce())
oauth_parameters.set_oauth_timestamp("1111111111")
oauth_parameters.set_oauth_version("1.0")
encoded_hash = util.base64_encode(util.sha256_encode(body))
oauth_parameters.set_oauth_body_hash(encoded_hash)

base_string = OAuth().get_base_string(url, method, oauth_parameters.get_base_parameters_dict())
```

### Sign a message

```
signature = OAuth().sign_message(base_string, signing_key_pem)
```

### Get the Authorization Header For a Request

```
"""
get_authorization_header(uri, method, payload, consumer_key, signing_key, timestamp):
    URI: A String of the full URI
    METHOD: A String representation of the HTTP Method of the Request (POST, GET)
    PAYLOAD: A String of the body of the request
    CONSUMER KEY: A String of the Consumer Key
    SIGNING KEY: A String of the PEM-formatted Private Key
    TIMESTAMP: A String of the 10-digit UNIX Timestamp to use for this request. 

"""

header = OAuth().get_authorization_header('https://www.example.mastercard.com", 'POST', '{"payload":"body"}', 'dummy_key', signing_key_pem, '1111111111')
```


### Setting the Authorization Header with Larky

```
def process(input, ctx):
    headers = input.headers
    body = input.body
    private_key_pem = vault.reveal(<private_key_alias>)
    consumer_key = <consumer_key>
    auth_header = OAuth.get_authorization_header(input.url, input.method, body, consumer_key, private_key_pem, ctx['timestamp'])
    headers['Authorization'] = auth_header
    input.headers = headers
    return input
``` 

### VGS Legacy Decrypt Operation

If you are using the previous VGS MasterCard OAuth decryption function, then you can enter those same function arguments as keyword arguments in the `vgs_legacy_signature()` function. In addition to the keyword arguments, two additional parameters are required:

1. `request` to contain the request object passed to the larky `process()` function, in order to extract the pertinent parts
2. `ctx` to contain the context object passed to the larky `process()` function, with a 10-digit unix timestamp contained in `'timestamp'`. This can be done with the FCO prior to calling Larky.

Note: The inclusion of the HTTP Request object means you no longer need to include the `hostname` parameter. 

#### Before: 

```
- name: github.com/verygoodsecurity/common/utils/auth/mastercard/SetAuthHeader
  parameters:
    keyHeader: "Private-Key"
    consumerKey: "<consumer key>"
    hostname: 'ctx.hostName'
```

#### After: 

```
operations:
  - - name: github.com/verygoodsecurity/common/utils/date-time/Now
      parameters:
        var: 'ctx.timestamp'
    - name: github.com/verygoodsecurity/common/compute/larky/http/Process
      parameters:
        script: >-
          load("@stdlib//base64", "base64")
          load("@vendor//MasterCard/oauth1", OAuth="OAuth")

          def process(input, ctx):
            headers = input.headers
            auth_header = OAuth().vgs_legacy_signature(
              keyHeader="Private-Key",
              consumerKey="<consumer key>",
              request=input,
              ctx=ctx
            )
            headers['Authorization'] = auth_header
            input.headers = auth_header
            return input
```
