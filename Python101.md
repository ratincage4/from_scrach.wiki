# 介绍

Python是一种解释型语言，写的就是源代码，无需编译

## 优点：
* Python免费、开源
* 第三方库丰富：web开发：django、flask、tornado；爬虫scrapy；科学计算：numpy、pandas
* 可移植，Windows、MacOS、Linux、Andorid、iOS
* 既支持面向过程，又支持面向对象

## 缺点：
* 运行速度慢
* 代码不能加密
* 强制缩进
* GIL全局解释器锁：任意时刻，只能有一个线程在解释器中执行

Ubuntu自带Python2和Python3，Windows 需手动下载安装
* 退出Python环境：exit() 或 quit()

## 注释
* 单行注释：# （快捷键：Ctrl+/）
* 多行注释：””” 或 ''' （三个双引号 或 三个单引号）
* Linux平台注释：在Linux系统中，py文件首行为 #!/user/bin/python3，用来指定Python解析器的路径
* 编码注释：# -- coding=utf-8 -- ，Python3默认编码方式为utf-8，所以不需要

## 快捷键
* 整个代码块右移：选中代码块，Tab
* 整个代码块左移：选中，Shift+Tab
* 注释：选中，Ctrl+/

## 变量：
无需指定变量类型，直接赋值，如 a=4
### 1. 基本数据类型：
数字num：整形int、浮点型float、复数complex、布尔型bool
```Python
a=4
print(a, type(a))
a=4.14
print(a, type(a))
a=4-2j  #Python中复数表示
print(a, type(a), a.real, a.imag)   #实数部分，虚数部分
a=True
print(a, type(a))
```
输出结果：
```Python Console
4 <class 'int'>
4.14 <class 'float'>
(4-2j) <class 'complex'> 4.0 -2.0
True <class 'bool'>
```
### 2. 高级数据类型：
字符串str、字典dict、元组Tuple、列表list
```Python
b='Zhao'
print(b, type(b))
b=()
print(b, type(b))
b=[]
print(b, type(b))
b={}
print(b, type(b))
```
输出结果：
```Python Console
Zhao <class 'str'>
() <class 'tuple'>
[] <class 'list'>
{} <class 'dict'>
```
### 变量命名规则
* 区分大小写
* a-z、A-Z、数字、下划线（_）
* 不能数字开头
* 不能用Python关键字
### 关键字 Keywords
| lambda | nonlocal | del | yield | raise | 
| ------ | ------ | ------ | ------ | ------ | 
| None | continue | for | False | try | 
True | def | from | class | while | 
and | finally | global | not | with | 
as | elif | if | or | is | 
assert | else | import | pass | 
break | except | in | return | 

## 运算符
### 1. 算术运算符：
+、-、*、/、%
指数：** 左边为底数，右边为指数 
地板除：// 结果忽略小数位，只保留整数位
若a=7，b=3，则 a**b = 343，a//b = 2
### 2. 逻辑运算符
and、or、not
### 3. 比较运算符
==、!=、>、<、>=、<=
### 4.赋值运算符
（算术运算的补充）
=、+=、-=、*=、/=、%=、**=、//=
| a += c | a=a+c |
| ------ | ------ |
| a %= c | a=a%c |
| a **= c | a=a**c |
| a //= c | a=a//c |

## 输出
1. 字符串格式化方法，使用%做占位符，%后跟变量类型
| %c | 字符 char |
| ------ | ------ |
| %s | 字符串str |
| %d 或 %i | 有符号十进制整数 |
| %f | 浮点实数 |

2. '{}'.format(name) 方式
```Python
name='Zhao'
sex='girl'
age=26
print('My name is %s , a %s , %d years old' %(name,sex,age))  #方式1
print('My name is {} , a {} , {} years old'.format(name,sex,age))  #方式2
```
## 输入
input方法获取键盘输入，接收的都是str类型，需要其他类型要手动转换
```Python
str = input('请输入数字1：')
print(str, type(str))
i =int(input('请输入一个数字2：'))
print(i, type(i))
```
控制台：
```Python Console
请输入数字1：49
49 <class 'str'>
请输入一个数字2：49
49 <class 'int'>
```