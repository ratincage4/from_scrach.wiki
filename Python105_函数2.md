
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

