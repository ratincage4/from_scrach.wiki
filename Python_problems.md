
```Python
for i in range(1,23,1):
'type' object is not iterable （迭代）
```

```Python
# key=lombda d:d[0] 根据key的ASCII码进行排序
print(sorted(dict1.items(), key=lambda d: d[0]))
```