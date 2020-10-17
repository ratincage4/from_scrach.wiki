
## 内置函数
Python内置的函数、Built-in Functions  
https://docs.python.org/3.10/library/functions.html  
https://www.runoob.com/python/python-built-in-functions.html  

### 数学运算函数
1. abs() 绝对值
2. round() 近似值（不一定是四舍五入，与Python版本和浮点数的精度有关）
3. pow() 求幂运算
4. divmod() 求余和商
5. max() 
6. min()
7. sum()
8. eval() 动态执行表达式
```Python
print(abs(10), abs(-10))  # 10 10
print(round(3.15, 1), round(-3.54))  # 3.1 -4

print(pow(2, 3))  # 8 与**相同
print(2**3)  # 8 
print(divmod(7, 3))  # (2, 1)

# 可迭代对象 iterable：列表、元组、集合
print(max(4, 18, 6))  # 18 max中可以是所有可迭代对象
print(min(4, 18, 6))  # 4
# sum(iterable[,start]) start为指定相加的参数，没有默认0
print(sum(range(50)))  # 1225 可以是所有可迭代对象
print(sum(range(50), 3))  # 1228

# eval(expression[,globals[,locals]])
# globals 必须是一个字典对象
a, b, c = 1, 2, 3
print(eval('a+b+c'))  # 6
print(eval('a+b+c', {'a': 10, 'b': 20, 'c': 30}))  # 60
print(a, b, c)
def test():
    print('Did I ran?')
    pass
eval('test()')  # Did I ran? 可以调用函数
```

### 类型转换函数
1. int() float() str()
2. ord()
3. chr()  
    chr(i) i为range(256)即0~255范围内的一个整数，返回值为i对应的ASCII码  
    i 可以是10进制也可以是16进制的数字
4. bool() 转换为布尔型
    下列对象相当于False：[] () {} 0 None 0.0 ''，其他为True
5. bin() 十进制转二进制
6. hex() 十进制转十六进制
7. oct() 十进制转八进制
8. list() 将元祖转换为列表
9. tuple()  
    tuple(iterable) 可迭代对象，可以是列表、字典、元组  
    字典转元组会返回字典key组成的元组
10. dict() 
    dict(**kwargs) 关键字  
    dict(mapping, **kwargs) 元素的容器（映射函数zip）  
    dict(iterable, **kwargs) 可迭代对象  
11. bytes() 转换为字节数组，数组中元素可变，每个元素值范围0~255

> 0x开头表示16进制；0b开头表示二进制；0o开头表示八进制 
 
```Python
print(chr(65), chr(86), chr(100))  # A V d
print(bin(10), bin(15))  # 0b1010 0b1111
print(hex(8), hex(10), hex(16))  # 0x8 0xa 0x10
print(oct(8), oct(10), oct(15))  # 0o10 0o12 0o17

tuple1 = (1, 2, 3)
print(list(tuple1))  # [1, 2, 3]
list1 = [7, 8, 9]
print(tuple(list1))  # (7, 8, 9)
dict1 = {'name': 'eric', 'age': 20}
print(tuple(dict1))  # ('name', 'age')

dict2 = dict(name='jimi', age=27)  # 关键字方式
print(dict2)  # {'name': 'jimi', 'age': 27}
# 映射函数方式构造字典
dict3 = dict(zip([1, 2, 3], ['一', '二', '三']))
print(dict3)  # {1: '一', 2: '二', 3: '三'}
# 可迭代对象
dict4 = dict([(1, 'one'), (2, 'two'), (3, 'three')])
print(dict4)  # {1: 'one', 2: 'two', 3: 'three'}

# 错误 string argument without an encoding
# print(bytes('你好Python!321'))
print(bytes('你好Python!321', encoding='utf-8'))
# b'\xe4\xbd\xa0\xe5\xa5\xbdPython!321'
```

### 序列操作函数
1. all() 用于判断给定的可迭代参数iterable中所有元素是否都为True，是返回True  
    0、空、None、False 之外都为True，**空元组、空列表返回值为True**  
    iterable 为元组或列表  
2. any()
3. sorted()
4. reverse()
5. range()
6. zip()
7. enumerate()
