**JSON** in Larky uses API for Python stdlib implementation 
Please refer to official [docs](https://docs.python.org/3/library/json.html)

To use JSON add this to your code:

```
load("@stdlib//json", "json")
```

To get parse JSON object use:

```
json.loads(dict(x = 1, y = "two")) # {'x':1, 'y':'two'}
```

```
json.loads("{'x':1, 'y':'two'}") # {'x':1, 'y':'two'}
```

To export JSON to string use:

```
json_str = json.dumps()
print(json_str)
```