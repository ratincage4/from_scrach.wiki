## 高级数据类型

三种序列：字符串、列表、字典
1. 支持索引和切片操作
2. _第一个索引为0时，指向左端；第一个索引为负数时，指向右端_

### 字符串
切片：截取字符串中其中一段内容。语法：[start: end: step]
字符串下标会越界，切片不会
```Python
str1 = "hello python!"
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
print(str1[::-1])  # 倒序输出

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


### 字典


### 元组

