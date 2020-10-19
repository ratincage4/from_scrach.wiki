# 面向对象
面向对象编程：OOP（Object Oriented Programming）  
面向过程：根据业务逻辑从上至下写代码（C）

## 类与对象
* 类就是一个模板，里面包含多个函数，函数实现各种功能  
    类包含三部分：类名、属性、方法（类名大驼峰）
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
self 和对象指向同一个内存地址，可以认为self就是对象的引用
