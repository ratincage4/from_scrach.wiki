# 介绍

Python是一种解释型语言，写的就是源代码，无需编译

### 优点：
1、Python免费、开源
2、第三方库丰富：web开发：django、flask、tornado；爬虫scrapy；科学计算：numpy、pandas
3、可移植，Windows、MacOS、Linux、Andorid、iOS
4、既支持面向过程，又支持面向对象

### 缺点：
1、运行速度慢
2、代码不能加密
3、强制缩进
4、GIL全局解释器锁：任意时刻，只能有一个线程在解释器中执行

Ubuntu自带Python2和Python3，Windows 需手动下载安装

控制台输出：print(“输出内容”)
退出Python环境：exit() 或 quit()

### 注释：
1、单行注释：# （快捷键：Ctrl+/）
2、 多行注释：””” 或 ''' （三个双引号 或 三个单引号）
3、Linux平台注释：在Linux系统中，py文件首行为 #!/user/bin/python3，用来指定Python解析器的路径
4、编码注释：# -- coding=utf-8 -- ，Python3默认编码方式为utf-8，所以不需要

### 变量：
无需指定变量类型，直接赋值，如 a=4
