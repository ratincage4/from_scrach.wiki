# 介绍

Python是一种解释型语言，写的就是源代码，无需编译

### 优点：
* Python免费、开源
* 第三方库丰富：web开发：django、flask、tornado；爬虫scrapy；科学计算：numpy、pandas
* 可移植，Windows、MacOS、Linux、Andorid、iOS
* 既支持面向过程，又支持面向对象

### 缺点：
* 运行速度慢
* 代码不能加密
* 强制缩进
* GIL全局解释器锁：任意时刻，只能有一个线程在解释器中执行

Ubuntu自带Python2和Python3，Windows 需手动下载安装

* 控制台输出：print(“输出内容”)
* 退出Python环境：exit() 或 quit()

### 注释：
* 单行注释：# （快捷键：Ctrl+/）
* 多行注释：””” 或 ''' （三个双引号 或 三个单引号）
* Linux平台注释：在Linux系统中，py文件首行为 #!/user/bin/python3，用来指定Python解析器的路径
* 编码注释：# -- coding=utf-8 -- ，Python3默认编码方式为utf-8，所以不需要

### 变量：
无需指定变量类型，直接赋值，如 a=4
1. 基本数据类型：数字num：整形int、浮点型float、复数complex、布尔型bool
2. 高级数据类型：字符串str、字典dict、元组Tuple、列表list
`a=4
print(a, type(a))
a=4.14
print(a, type(a))
a=4-2j  #Python中复数表示
print(a, type(a), a.real, a.imag)   #实数部分，虚数部分
a=True
print(a, type(a))`