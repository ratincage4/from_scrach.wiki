
## 函数定义+调用
```Python
# 函数定义
def hello():
    ''' 函数说明 function declaration
    print hello information
    :return: null
    '''
    print('hello world!')
    print('hello python!')
    pass
# 函数调用
hello()
```

## 带参函数
```Python
def info(name, age, hobby):
    print('%s的年龄为%d，爱好是%s' % (name, age, hobby))
    pass  # zhao的年龄为26，爱好是football
info('zhao', 26, 'football')
```
### 参数的分类：

* 形式参数：形参，只是意义上的一种参数，定义时不占用内存地址，只是一个占位符  
* 实际参数：实参，实际数据，占用内存地址
  
#### 1. 必选参数
```Python
def sum(a, b):  # 形式参数
    sum = a+b
    print(sum)
    pass
sum(4, 9)  # 实际参数；在调用时，必选参数必须全部赋值
# sum(3)  # 错误 missing 1 required positional argument
```

#### 2. 默认参数（缺省参数）
```Python
def sum1(a=13, b=4):
# def sum1(a=13, b):  # 错误 默认参数必须放在参数列表最后
# def sum1(a, b=4):  # 正确
    print('默认参数的使用：a+b=%d' % (a+b))
    pass
sum1()  # 默认参数的使用：a+b=17
sum1(2)  # 6 a=2,b=4
```

#### 3. 可选参数（不定长参数）
一个函数有时候会处理比当初声明的参数要多，这就是不定长参数，定义函数时不声明参数名， 当参数个数不确定时使用。  
加一个星号（*）的变量args会存放所有未命名的变量参数，args为元组  
```Python
def get_com(*args):
    print(args, type(args))
    pass
get_com(1)  # (1,) <class 'tuple'>
get_com(1, 3, 5, 7)  # (1, 3, 5, 7) <class 'tuple'>

def get_sum(*args):
    sum = 0
    for items in args:
        sum += items
        pass
    print('sum=%d' % sum)
    pass
get_sum(1, 3, 5, 7)  # sum=16
```  

#### 4. 关键字可变参数
两个星号（**）的变量kwargs会存放命名参数，即形如key=value的参数，kwargs为字典，key必须是字符串  
```Python
def key_func(**kwargs):
    print(kwargs, type(kwargs))
    pass
key_func()  # {} <class 'dict'>
dict1 = {'name': 'zhao', 'age': 26}
key_func(**dict1)  # {'name': 'zhao', 'age': 26} <class 'dict'>
key_func(name='lee', age=21)  # {'name': 'lee', 'age': 21}
```
函数调用时，如果直接传入一个字典，那么需要在字典名前加双星号（**）  
也可以直接用赋值的方式传入参数  

#### 5. 组合参数
``` Python
# 可选参数args必须放在关键字可选参数kwargs之前
def complex_func(*args, **kwargs):
    print(args, kwargs)
    pass
complex_func()  # () {}
complex_func(1, 2, 3, name='kris')  # (1, 2, 3) {'name': 'kris'}
complex_func(name='kris')  # () {'name': 'kris'}
```

## 返回值
* 函数内部有return，就可以返回实际的值，否则返回None  
* 可以返回任意类型，取决于return后面元素的类型
* 在一个函数体内，可以有多个return值，但只能返回一个return
* 如果函数体内执行了return，意味着函数就执行完成退出了，return后面的代码将不会被执行
```Python
# start~end 区间内整数累加
def cal_sum(start, end):
    sum = 0
    while start <= end:
        sum += start
        start += 1
        pass
    return sum  # 返回整形
print(cal_sum(5,10))  # 45

def return_any_type():
    return 1, 2, 3  # <class 'tuple'>
    return {'name': 'tom'}  # <class 'dict'> This code is unreachable
print(type(return_any_type()))
```

## 嵌套调用
在一个函数内部调用另一个函数，可以访问另一个函数的变量，但不能重新赋值（rebind）  
```Python
def func1():
    print('func1', end=' ')
    pass
def func2():
    print('func2', end=' ')
    func1()
    print('func2', end=' ')
    pass
func2()  # func2 func1 func2 
```

## 案例
#### 1. 列表奇数位的元素返回一个新的列表
```Python
def odd_list(*args):
    i = 0
    out_list = []
    while i < len(args):
        if i % 2 != 0:
            out_list.append(args[i])
            pass
        i += 1
        pass
    return out_list
print(odd_list(0,1,2,3,4,5,6,7))  # [1, 3, 5, 7]
```
#### 2. 传入的字典每个value的长度只保留前二，返回新的字典
```Python
def only_two(**kwargs):
    dict_two = {}  # 新字典
    print(kwargs)
    for key, value in kwargs.items():
        if len(value) > 2:
            value1 = value[0:2]
        else:
            value1 = value
        dict_two[key] = value1
        pass
    return dict_two
dict_old = {'name': 'zhao', 'age': '26', 'pro': 'none'}
print(only_two(**dict_old))  # {'name': 'zh', 'age': '26', 'pro': 'no'}
```