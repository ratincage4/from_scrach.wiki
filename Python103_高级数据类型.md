## 高级数据类型

三种序列：字符串、列表、元组，支持索引
| list | 'aa' | 2 | 3.14 | 'hello' | True |
| --- | --- | --- | --- | --- | --- |
| 正向元素索引值 | 0 | 1 | 2 | 3 | 4 |
| 反向元素索引值 | -5 | -4 | -3 | -2 | -1 |

### 共有方法
1. 合并：+ 字符串、列表、元组共用
2. 复制：* 字符串、列表、元组共用
3. 是否存在：in 字符串、列表、元组、字典共用
```Python
list_a = list(range(3))
list_b = list(range(3, 7))
print(list_a+list_b)  # [0, 1, 2, 3, 4, 5, 6]
tuple_a = tuple(range(2))
tuple_b = tuple(range(3, 5))
print(tuple_a+tuple_b)  # (0, 1, 3, 4)
print(list_a*2)  # [0, 1, 2, 0, 1, 2]
print(tuple_a*3)  # (0, 1, 0, 1, 0, 1)
print(3 in tuple_b)  # True
dict_a = {'name': 'John'}
print('name' in dict_a)  # True
print('John' in dict_a)  # False 判断的是value，不是key
print('age' in dict_a)  # False
```

### 字符串
```Python
str1 = "hello python!"
print('字符串长度：%d' % len(str1))  # 13
print('第一个单词首字母变大写：%s' % str1.capitalize())
print('每个单词首字母变大写：%s' % str1.title())
print('每个字母大写变小写、小写变大写：%s' % str1.swapcase())
str1_up = str1.upper()  # HELLO PYTHON! 全变大写
str1_up_low = str1.lower()  # hello python! 全变小写
print(str1_up, str1_up_low)

print(str1.find('p'))  # 返回6，对应的子字符串首元素的下标值
print(str1.find('z'))  # 不存在，返回-1
print(str1.find('L'))  # 区分大小写，返回-1
print(str1.index('p'))  # 字符串存在时，和 find()函数用法一样
# print(str1.index('L'))  # 不存在时，报错 substring not found
print(str1.startswith('he'))  # True 是否以字符串开头
print(str1.endswith('n'))  # False 是否以字符串结尾

# 字符串截取 slice
print(str1[0])  # h 下标从0开始
print(str1[1:5])  # ello 不包含end
print(str1[1:])  # ello python! end可省略，取到最后
print(str1[:3])  # hel start可省略，默认0
print(str1[::-1])  # !nohtyp olleh 倒序输出
print(str1[2:40])  # llo python! 截取不会越界
# 右边数第七个字符至左数下标为九的字符串
print(str1[-7:10])  # pyth start为负数时，指向右端。-7指从右边数第七个字符

print(str1.isalnum())  # False 至少有一个字符且都是字母或数字返回True
print(str1.isalpha())  # False 至少有一个字符且都是字母返回True
print(str1.isdigit())  # False 至少有一个字符且都是数字返回True

str2 = '    blank    '
print('去除两边空格：%s' % str2.strip())
print('去除左边空格：%s' % str2.lstrip())
print('去除右边空格：%s' % str2.rstrip())
str3 = str2  # 只是把str2的内存地址赋给了str3
print('str2在内存中位置：%s' % id(str2))
print('str3在内存中位置：%s' % id(str3))  # 内存地址相同

# 将连接符加入到字符串每个元素之间
between = '_'
print(between.join(str1))  # h_e_l_l_o_ _p_y_t_h_o_n_!

# 分割字符串
sentence = 'hello python! hello world!'
# 以空格分隔，包括 \n
print(sentence.split())  # ['hello', 'python!', 'hello', 'world!']
# print(sentence.split(''))  # 报错 empty separator
# 以字符h分割，区分大小写，不再有h
print(sentence.split('h'))  # ['', 'ello pyt', 'on! ', 'ello world!']
# 以字符h分割成3个
print(sentence.split('h', 2))  # ['', 'ello pyt', 'on! hello world!']
print(sentence.count('he'))  # 字符串中子字符串的数量

# str.replace(old, new[, max])
# 字符串替换，max可选，不超过max次
print(sentence.replace('hello', 'hi'))  # hi python! hi world!
print(sentence.replace('hello', 'hi', 1))  # hi python! hello world!
```

### 列表
* 数据项可以改变，内存地址不会改变
```Python
list1 = [1, 2, 3.14, 'hello', True]
print('列表长度：%d' % len(list1))
print(list1)  # 输出完整列表

# 列表截取，与字符串相同
# print(list1[0])  # 输出第一个元素
# print(list1[1:3])  # 截取2~3个元素
# print(list1[2:])  # 第3个元素至最后
# print(list1[::-1])  # 倒序输出
# print(list1*2)  # 输出多次列表中的数据

list1.append(['python', 'world'])  # 列表末尾添加一个新对象，可以嵌套列表
# list1.append(4, 9)  # append() takes exactly one argument (2 given)
print(list1)  # [1, 2, 3.14, 'hello', True, ['python', 'world']]

list2 = [2, 9, 'python']
list2.insert(1, 'new')  # index=1处插入元素，其他后移
print(list2)  # [2, 'new', 9, 'python']

list3 = list(range(5))
print(list3)  # [0, 1, 2, 3, 4]
list2.append(list3)  # 最后添加元素或列表，作为一个元素
print(list2)  # [2, 'new', 9, 'python', [0, 1, 2, 3, 4]]

list4 = [4, 6, True]
list4.extend([22, 'ni', 'hao'])  # 作为元素加到列表最后，多个
print(list4)  # [4, 6, True, 22, 'ni', 'hao']

list1[0] = 'one'  # 修改元素
print(list1)  # ['one', 2, 3.14, 'hello', True, ['python', 'world']]
del list1[1]  # 删除单个元素
print(list1)  # ['one', 3.14, 'hello', True, ['python', 'world']]
del list1[1:3]  # 批量删除多个元素
print(list1)  # ['one', True, ['python', 'world']]
list1.remove(True)  # 根据元素值移除元素
print(list1)  # ['one', ['python', 'world']]
list1.pop()  # 默认移除最后一个元素
print(list1)  # ['one']
list1.pop(0)  # 根据索引值移除元素
print(list1)  # []

print(list4.count('ni'))  # 1 统计指定元素出现的次数
print(list4.index('hao'))  # 5 指定元素的索引值
# index(value,start,stop) # 索引下标start~stop之间，元素值为value的索引值
# print(list4.index('hao', 2, 4))  # 'hao' is not in list
list4.reverse()  # 反转列表
print(list4)  # ['hao', 'ni', 22, True, 6, 4]
# list4.sort()  # 列表中元素类型不同，不能用sort
list5 = ['zz', 'hh', 'a', 'o']
list5.sort()
print(list5)  # ['a', 'hh', 'o', 'zz']
```

### 字典
以键值对的形式创建{'key':'value', 'key':'value'}  
可以增删改查  
无序，键(key)不能重复，只能是不可变类型，如数字、字符串、元组  
修改：dict.update(dict2)，update中dict2必须是字典
```Python
dict1 = {'name': 'zhao'}
dict1['name'] = 'Zhao'  # 修改，key一样，value后面的覆盖前面的
dict1['age'] = '26'  # 直接添加
print(dict1)  # {'name': 'Zhao', 'age': '26'}
print(dict1['name'])  # Zhao
# 获取所有键、值、元素
print(dict1.keys())  # dict_keys(['name', 'age']) 列表类型
print(dict1.values())  # dict_values(['Zhao', '26'])
print(dict1.items())  # dict_items([('name', 'Zhao'), ('age', '26')])
for items in dict1.items():  # 如果只是dict1，返回所有键的值
    print(items, end=' ')
    pass  # ('name', 'Zhao') ('age', '26')
print(type(items))  # <class 'tuple'>

for key, value in dict1.items():
    print(key+'_'+value, end=' ')
    pass  # name_Zhao age_26
print('\n')

# 修改，key存在的话，修改值；不存在的话，添加
dict1.update({'name': 'Lin', 'sex': 'Female'})
print(dict1)  # {'name': 'Lin', 'age': '26', 'sex': 'Female'}

# sorted 排序
# key=lombda d:d[0] 根据key的ASCII码进行排序
print(sorted(dict1.items(), key=lambda d: d[0]))
# [('age', '26'), ('name', 'Lin'), ('sex', 'Female')]

# key=lombda d:d[1] 根据value的ASCII码进行排序
print(sorted(dict1.items(), key=lambda d: d[1]))
# [('age', '26'), ('sex', 'Female'), ('name', 'Lin')]

del dict1['sex']  # 删除指定键
print(dict1)  # {'name': 'Lin', 'age': '26'}
dict1.pop('age')  # 也是通过指定键
print(dict1)  # {'name': 'Lin'}
```

### 元组
元组与列表相似，但不可变，可以对元组内部列表进行修改
```Python
tuple2 = ()  # 空元组
tuple0 = (23)  # 元组中只有一个元素时，会被当做整形处理
tuple1 = (23,)
print(tuple0, type(tuple0))  # 23 <class 'int'>
print(tuple1, type(tuple1))  # (23,) <class 'tuple'>
print(type(tuple2), id(tuple2))  # <class 'tuple'> 11927592
tuple2 = (1, 2, 3.14, 'hello', [4, 5, 6])
print(id(tuple2))  # 19464232 同一变量元组内容改变，内存地址也变

print(tuple2)  # (1, 2, 3.14, 'hello', [4, 5, 6])
print('tuple2元组的长度：%d' % len(tuple2))  # 5
for items in tuple2:
    print(items, end=' ')
    pass  # 1 2 3.14 hello [4, 5, 6]
print('\n')
print(tuple2[2])  # 3.14
print(tuple2[2:4])  # (3.14, 'hello')
print(tuple2[::-1])  # ([4, 5, 6], 'hello', 3.14, 2, 1)
print(tuple2[::-2])  # ([4, 5, 6], 3.14, 1)
print(tuple2[-2:-4])  # () 也就是-2至-4之间正向没有元素
print(tuple2[-2:-4:-1])  # ('hello', 3.14) 反向取，有元素

tuple2[4][0] = 'change'  # 对元组内部列表进行修改
print(tuple2)  # (1, 2, 3.14, 'hello', ['change', 5, 6])

tuple3 = tuple(range(5, 10))
print(tuple3)  # (5, 6, 7, 8, 9)
print(tuple3.count(6))  # 1 统计元素出现的次数
```
