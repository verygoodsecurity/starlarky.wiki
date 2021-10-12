**JSON** in Larky uses API for Python stdlib implementation 
Please refer to official [docs](https://docs.python.org/3/library/json.html)

To use JSON add this to your code:

```
load("@stdlib//json", "json")
```

To get parse JSON object use:

```
j = json.loads(dict(x = 1, y = "two")) # {"x": 1, "y":"two"}
```

```
j = json.loads('{"x":1, "y":"two"}') # {"x": 1, "y":"two"}
print(j['x']) # 1 
```

To export JSON to string use:

```
json_str = json.dumps(j) 
print(json_str) # '{"x":1,"y":"two"}'
```