
```Python
for i in range(1,23,1):
'type' object is not iterable （迭代）
```

```Python
# key=lombda d:d[0] 根据key的ASCII码进行排序
print(sorted(dict1.items(), key=lambda d: d[0]))
```

```Python
tup1 = (49, 6, 24, 35, 4)
print(sorted(tup1, key=lambda x: x-1))  # [4, 6, 24, 35, 49]
print(sorted(tup1, key=lambda x: x*-1))  # [49, 35, 24, 6, 4]
```

```Python
tup2 = ('a', 'b', 'C', 'd')
print(sorted(tup2))  # ['C', 'a', 'b', 'd']
print(sorted(tup2, key=str.lower))  # ['C', 'a', 'b', 'd']
```

可变的数据类型、可迭代的数据类型

import time