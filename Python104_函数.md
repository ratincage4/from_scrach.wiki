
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

#### 3. 可选参数
#### 4. 关键字参数