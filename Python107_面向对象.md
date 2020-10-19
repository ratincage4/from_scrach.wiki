# 面向对象
面向对象编程：OOP（Object Oriented Programming）  
三大特征：封装、继承、多态  
* 封装：使用初始化构造方法将内容封装到对象中，通过对象直接或者self来获取被封装的内容  
* 继承：子类继承父类的内容，包括属性和方法  
* 多态：子类继承父类，子类重写父类方法  
面向过程：根据业务逻辑从上至下写代码（C）  

## 类与对象
* 类就是一个模板，里面包含多个函数，函数实现各种功能  
    类包含三部分：类名（大驼峰）、属性、方法  
* 对象是根据模板创建的实例，通过实例对象可以执行类中的函数  

## 实例方法与属性
* 实例方法在类内部，必须包含 self 参数，且为第一个参数，占位符  
    下方 eat(self)就是实例方法。可以是任意字符串，不一定是 self，效果相同  
    实例方法归于类的实例所有  
* 类属性：定义在类里面、方法外面的属性  
* 实例属性：定义在类的方法里面使用 self 引用的属性  
> 类属性和实例属性系统分配内存空间时候不一样  

```Python
class Person:  # 类 (object)可省略
    name = 'zhao'  # 类属性
    age = 26
    def __init__(self):
        self.major = 'computer'  # 实例属性
        pass
    def eat(self):  # 实例方法
        print('eat')
        pass

xl = Person()  # 对象 ()不可省略
xl.hobby = 'sport'  # 添加实例属性
xl.age = 18  # 修改
print(xl.name, xl.age, xl.major, xl.hobby, end=' ')
xl.eat()  # zhao 18 computer sport eat

xm = Person()  # xm不会有hobby属性
# 将hobby放在__init__(self)中，作为初始化数据
```

## __init__方法
初始化方法：创建新对象时，自动执行的方法，用来定义实例属性和初始化数据；可以传参

```Python
class InitPerson:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        pass
    def eat(self, food):
        print('{}喜欢吃{}'.format(self.name, food))

xz = InitPerson('小张', 24)
print(xz.name, xz.age)  # 小张 24
xz.eat('苹果')  # 小张喜欢吃苹果

xh = InitPerson('小花', 22)
print(xh.name, xh.age)  # 小花 22
xh.eat('橘子')  # 小花喜欢吃橘子
```

## self
self 和对象指向同一个内存地址，self是对象，而非类  
某个对象调用类的方法时，Python解释器会把对象作为第一个参数传递给 self  
self 只有在类中定义实例方法的时候才有意义  
self 名字可以更改成其他任意名字，只是约定俗成 self

```Python
class Car:
    def self_id(self):
        print(self)  # <__main__.Car object at 0x03061688>
        print('self id is', id(self))  # self id is 60167816
        pass

bmw = Car()
bmw.self_id()
print(bmw)  # <__main__.Car object at 0x03061688>
print('对象id is', id(bmw))  # 对象id is 60167816
```

## 魔法方法
Python内置好的特定方法，会自动被调用  
* 初始化__init__ ：用来做对象属性初始化，相当于构造方法  
    接受类的实例 self，并对其进行构造  
* 转字符串__str__ ：将对象转换成字符串，自定义格式  
* 创建实例对象__new__ ：创建并返回一个实例对象，调用一次获得一个对象  
    主要用来做单例模式，可以控制创建对象的一些属性限定  
    必须有return，返回该实例  
    至少有一个参数是 cls，代表要实例的对象，Python解释器自动提供  
* 获取类__class__ ：获得已知对象的类（对象.__class__）  
* 删除__del__ ：程序运行结束后，销毁对象，释放资源  
* 类的继承__mro__：显示类的依次继承关系 （类名.__mro__）  

> 实例化过程中首先执行__new__函数，返回object，之后才会执行__init__函数  

```Python
class Animal:
    def __init__(self, name, color):
        self.name = name
        self.color = color
        print('----执行__init__函数----')
    def __str__(self):
        return 'name is %s, color is %s' % (self.name, self.color)
    def __new__(cls, *args, **kwargs):
        print('----执行__new__函数----')
        return object.__new__(cls)  # 这里真正创建对象实例

dog = Animal('wangwang', 'white')
print(dog)
# ----执行__new__----
# ----执行__init__----
# name is wangwang, color is white
```

## 案例
双人对战
```Python
import time
class Gamer:
    def __init__(self, name, blood):
        self.name = name
        self.blood = 100  # 以init函数中的初始值为准
    def tong(self, enemy):
        enemy.blood -= 10
        print('【{}】捅了【{}】一刀'.format(self.name, enemy.name))
    def kan(self, enemy):
        enemy.blood -= 15
        print('【{}】砍了【{}】一大刀'.format(self.name, enemy.name))
    def pill(self):
        self.blood += 10
        print('【{}】吃了一颗补血药'.format(self.name))
    def __str__(self):
        return '【{}】还剩【{}】血量'.format(self.name, self.blood)

ximen = Gamer('西门吹雪', 100)
yegu = Gamer('叶孤城', 0)

while True:
    if ximen.blood<=0 or yegu.blood<=0:
        break
    print('------------------------------')
    ximen.tong(yegu)
    print(ximen, '----', yegu)
    print('------------------------------')
    yegu.kan(ximen)
    print(ximen, '----', yegu)
    print('------------------------------')
    ximen.pill()
    print(ximen, '----', yegu)
    time.sleep(1)  # 暂停（休眠）一秒钟
    pass
print('对战结束！')
```