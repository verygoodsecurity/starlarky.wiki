Larky support for URL parsing functionality is based in [urllib.parse](https://docs.python.org/3/library/urllib.parse.html) lib. Please see documentation for a more detailed method breakdown.

Supported methods:
* urlparse
* urlsplit
* urlunparse
* urlunsplit
* parse_qsl
* parse_qs

For how to use, see examples below:
```python
load("@stdlib//urllib/parse", "parse")

res_parse = parse.urlparse(('http://netloc/path;parameters?query=argument#fragment'))
print(res_parse.scheme, res_parse.netloc, res_parse.path, res_parse.params, res_parse.query, res_parse.fragment)
#>>> http netloc /path parameters query=argument fragment

res_split = parse.urlsplit('http://www.cwi.nl:80/%7Eguido/Python.html')
print(res_split.netloc)
#>>> 'www.cwi.nl:80'

tuple_unparse = ('http', 'netloc', '/path', 'parameters', 'query=argument', 'fragment')
print(parse.urlunparse(tuple_unparse))
#>>> 'http://netloc/path;parameters?query=argument#fragment'

tuple_unsplit = ('http', 'www.cwi.nl:80', '/%7Eguido/Python.html', '', '')
print(parse.urlunsplit(tuple_unsplit))
#>>> 'http://www.cwi.nl:80/%7Eguido/Python.html'

res_parse_qsl = parse.parse_qsl('key=\\u0141%C3%A9', encoding='utf-8')
print("parse_qsl result: ", res_parse_qsl)
#>>> [('key','\\xc5\\x81\\xc3\\xa9')]

URL='https://someurl.com/with/query_string?i=main&mode=front&sid=12ab&enc=+Hello'
parsed_url = parse.urlparse(URL)
print(parse.parse_qs(parsed_url.query))
#>>> {"i": ["main"], "mode": ["front"], "sid": ["12ab"], "enc": [" Hello"]}

```