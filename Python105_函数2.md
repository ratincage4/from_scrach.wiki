
## 局部变量与全局变量
* 局部变量：在函数内部定义的变量，作用域仅为函数内部，为了临时保存数据
* 全局变量：作用域为整个文件  

对于不可变数据类型：整数int、浮点数float、字符串str、元组tuple：
* 局部变量优先级高于全局变量，当出现重复定义时，会优先使用局部变量
* 如果要在函数内部修改全局变量，那么必须先用global关键字进行声明  

对于可变数据类型：列表list、字典dict：  
* 无需用global，可以直接在函数内部修改全局变量
```Python
name = 'Amy'
def change_global():
    global name
    name = 'Bob'
    print(name)
    pass
change_global()  # Bob
```

## 参数引用传值
Python中，值靠引用传递，可以用id()查看一个对象的引用是否相同，id是内存地址  
a=1相当于：在栈中开辟一块内存空间，用a标识，里面存放的是1的内存地址0x1111之类  
更改a=2时，a里面存放的变成2的内存地址0x1112  
Python赋值：不是传值，而是对象的地址，引用对象
```Python
# 不可变数据类型
a = 1
def func(x):
    print('x_id：{}'.format(id(x)))  # 1570809776 id相同，对同一个内存地址的引用
    x = 2
    print('x_id after change：{}'.format(id(x)))  # 1570809792 id改变
    pass
print('a_id：{}'.format(id(a)))  # 1570809776
func(a)

# 可变数据类型
li=[]
def can_change(params):
    li.append([1, 2, 3, 4, 5])
    print('params_id:{}'.format(id(params)))  # 48013800
    pass
print('before change li_id:{}'.format(id(li)))  # 48013800
can_change(li)
print('after change li_id:{}'.format(id(li)))  # 48013800
```

## 匿名函数
* 用lambda关键字创建匿名函数，没有名字，不用def关键字创建  
* lambda 参数1,参数2,参数3,……:执行代码表达式  
* 参数可以有1~n个；表达式有且只有一个，而且是表达式，不是语句
* 匿名函数自带return，return的结果是表达式结果
```Python
test = lambda x, y: x+y
print(test(2, 3))  # 5
```
* 三元运算
```Python
# 替换传统双分支if else
age = 25
print('adult' if age>=18 else 'teenager')  # adult
# lambda
bigger = lambda x, y: x if x > y else y
print(bigger(2, 3))  # 3
# 直接调用
rs = (lambda x, y: x if x > y else y)(14, 49)
print(rs)  # 49
```
* 缺点：只能是单个表达式，仅能封装有限逻辑，仅限于实现简单功能

## 递归函数
* 在一个函数内不调用其他函数，而是自己本身
* 必须有一个结束条件，否则会一直递归下去，直至最大递归深度998报错
* 缺点：容易导致栈溢出，内存资源紧张，甚至内存泄漏
```Python
# 阶乘 5! = 5*4*3*2*1
def factorial(n):
    if n == 1:
        return 1
    return n*factorial(n-1)
print(factorial(5))  # 120
```
> 递归是先全部进去，最后反向return出结果  
f5=5\*f4    f4=4\*f3    f3=3\*f2    f2=2\*f1    f1=1  
反向返回：n=1,return f(1)=1  ==>  
n=2,return f(1)\*2=1\*2  ==>  
n=3,return f(2)\*3=1\*2\*3  ==>  
n=4,return f(3)\*4=1\*2\*3\*4  ==>  
n=5,return f(4)\*5=1\*2\*3\*4\*5=120  

#### 模拟文件遍历
```Python
# 模拟文件（树形结构）的遍历
import os # 引入文件操作模块
def find_file(file_path):
    # 得到该路径下面的所有文件或文件夹
    list_rs = os.listdir(file_path)
    for file_name in list_rs:
        # 获取完整的文件路径
        full_path = os.path.join(file_path, file_name)
        # full_path = file_path + file_name # 错误 缺少\
        # 如果还是文件夹 isdir
        if os.path.isdir(full_path):
            find_file(full_path)  # 递归遍历此文件夹下的文件
        else:  # 是文件的话，输出文件名
            print(file_name)
    if len(list_rs) == 0:
        print('file is empty')
    pass
find_file('E:\AIWL\Python')
find_file('E:\AIWL\English')
```
## 内置函数
Python内置的函数、Built-in Functions  
https://docs.python.org/3.10/library/functions.html  
https://www.runoob.com/python/python-built-in-functions.html  

#### 常用数学运算函数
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

#### 类型转换函数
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

