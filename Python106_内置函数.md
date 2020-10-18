
## 内置函数
Python内置的函数、Built-in Functions  
https://docs.python.org/3.10/library/functions.html  
https://www.runoob.com/python/python-built-in-functions.html  

### 数学运算函数
* abs( ) ：绝对值
* round( ) ：近似值（不一定是四舍五入，与Python版本和浮点数的精度有关）
* pow( ) ：求幂运算
* divmod( ) 求余和商
* max( )  、 min( ) 、 sum( )
* eval( ) ：动态执行表达式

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
* int( ) 、 float( ) 、 str( )
* ord( ) ：以一个字符串（Unicode 字符）作为参数，返回对应的 ASCII 数值，或者 Unicode 数值。
* chr( ) ：chr(i) i为range(256)即0~255范围内的一个整数，返回值为i对应的ASCII码  
    i 可以是10进制也可以是16进制的数字
* bool( ) ：转换为布尔型
    下列对象相当于False：[] () {} 0 None 0.0 ''，其他为True
* bin( ) ：十进制转二进制
* hex( ) ：十进制转十六进制
* oct( ) ：十进制转八进制
* list( ) ：将元祖转换为列表
* tuple( ) ：tuple(iterable) 可迭代对象，可以是列表、字典、元组  
    字典转元组会返回字典key组成的元组
* dict( ) ：  
    dict(**kwargs) 关键字  
    dict(mapping, **kwargs) 元素的容器（映射函数zip）  
    dict(iterable, **kwargs) 可迭代对象  
* bytes( ) ：转换为字节数组，数组中元素可变，每个元素值范围0~255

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
序列包含 str、list、tuple
* all( ) ：用于判断给定的可迭代参数iterable中所有元素是否都为True，是返回True  
    0、空、None、False 之外都为True，**空元组、空列表返回值为True**  
    iterable 为元组或列表  
* any( ) ：用于判断给定的可迭代参数iterable中所有元素是否都为False，是返回False  
    即只要有一个元素为True，就返回True，相当于‘or’，all()相当于‘and’  
    0、空、False 外都为True  
* sorted( )：sorted(iterable[, key=none, reverse=False])   
    key：用来比较的元素，只有一个参数，来自可迭代对象，指定可迭代对象中的一个元素来进行排序  
> sort 与 sorted 区别：  
sort 只能用在 list 上，sorted 可以对所有可迭代对象进行排序操作  
list 的 sort 方法返回的是对已知列表进行操作，内建函数 sorted 方法返回的是一个新的列表  

* reverse( )  
* range( ) ：range(start, stop[, step]) 前包后不包  
* zip( ) ：用于将可迭代对象作为参数，将对象中对应元素一一打包成元组，返回由这些元祖组成的列表  
    如果各个迭代器的元素个数不一样，则取最短对象的长度  
    利用 * 号操作符，可以将元祖解压成列表，*zip()为zip()函数的逆过程  
* enumerate( ) ：将一个可遍历的数据对象（列表、元组、字符串等）组合为一个索引序列，同时列出下标和数据  
    enumerate(sequence[, start=0])  start为下标起始位置  
    返回 enumerate（枚举）对象，一般用在for循环中  

```Python
li0 = []
li1 = [1, 2, 3]
li2 = [0, 1, 2, 3]
print(all(li0), all(li1), all(li2))  # True True False
print(any(li0), any(li1), any(li2))  # False True True

tup1 = (49, 6, 24, 35, 4)
print(sorted(tup1))  # [4, 6, 24, 35, 49]
print(sorted(tup1, reverse=True))  # [49, 35, 24, 6, 4]
print(sorted(tup1, key=lambda x: x-1))  # [4, 6, 24, 35, 49]
print(sorted(tup1, key=lambda x: x*-1))  # [49, 35, 24, 6, 4]
tup2 = ('a', 'b', 'C', 'd')
print(sorted(tup2))  # ['C', 'a', 'b', 'd']
print(sorted(tup2, key=str.lower))  # ['C', 'a', 'b', 'd']

s1 = [1, 2, 3]
s2 = [1, 2]
s3 = ['a', 'b', 'c']
li3 = zip(s1, s3)  # l13为zip类型
print(list(li3))  # [(1, 'a'), (2, 'b'), (3, 'c')]
li4 = zip(s2, s3)
print(list(li4))  # [(1, 'a'), (2, 'b')]
# *zip解压成原先的数据
s11, s33 = zip(*zip(s1, s3))
print(s11, s33)  # (1, 2, 3) ('a', 'b', 'c')

seasons = ['Spring', 'Sum', 'Fall', 'W']
enum1 = enumerate(seasons, start=2)
print(list(enum1))  # [(2, 'Spring'), (3, 'Sum'), (4, 'Fall'), (5, 'W')]
for i, element in enumerate(seasons):
    print(i, ':', element, end=' ; ')
    pass  # 0 : Spring ; 1 : Sum ; 2 : Fall ; 3 : W ; 
```

### 集合set
无序且不重复的元素集合
* add( ) 
* clear( )
* difrence( ) ：差集  
    a.difference(b)：a中存在的-b中存在的
* intersection( ) ：交集，a、b中都有的
* union( ) ：并集， a|b ，a、b中所有不重复的元素
* pop( ) ：随机移除一个元素，返回此元素值，并将此元素从集合中删除
* discard( ) ：移除指定元素，返回值为None
> discard( ) 与 remove( ) 区别：remove( )移除不存在元素时会发生错误；discard( )不会
* update( ) ：修改集合，添加新的元素或集合到集合中，重复的会忽略

```Python
set1 = {1, 'a', True}
print(set1, type(set1))  # {1, 'a'} <class 'set'>
set2 = set(seasons)
print(set2)  # {'Fall', 'W', 'Sum', 'Spring'}
set1.add('Pyt')
print(set1)  # {1, 'a', 'Pyt'}
set1.clear()
print(set1)  # set()

set3 = {3, 49, 23}
set4 = {49, 24, 4}
print(set3.difference(set4))  # {3, 23}
print(set3-set4)  # {3, 23} 与difference相同
print(set3.intersection(set4))  # {49}
print(set3.union(set4))  # {49, 3, 4, 23, 24}
print(set3 | set4)  # {49, 3, 4, 23, 24} 与union相同

print(set4.pop())  # 24
print(set4)  # {49, 4}
print(set3.discard(49))  # None
print(set3.discard(100))  # 不会报错
print(set3)  # {3, 23}

set3.update(set4)
print(set3)  # {49, 3, 4, 23}
```

### 案例
```Python
# 大小和尚100个，馒头100个，大和尚一人三个馒头，小和尚三人一个馒头
# 求大小和尚各有多少个
for dahe in range(1, 100):
    if int(dahe * 3 + (100 - dahe) / 3) == 100:
        print('大和尚', dahe, '个，小和尚', 100 - dahe, '个')
        pass  # # 大和尚 25 个，小和尚 75 个
    pass

# 找出列表中唯一一个只出现过一次的数字
li_a = [4,15,4,8,4,15]
set_a = set(li_a)  # 去除重复的，所有数字
print(set_a)  # {8, 4, 15}
for i in set_a:
    li_a.remove(i)
    pass
set_b = set(li_a)  # 只剩重复的
print(set_b)  # {4, 15}
# 方法1：遍历找出在a不在b的元素
for i in set_a:
    if i not in set_b:
        print(i)
        pass
    pass
# 方法2：-或difference()取差集
set_final = set_a-set_b  # {8}
print(list(set_final)[0])  # 8
```