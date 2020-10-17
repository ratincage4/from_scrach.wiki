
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

