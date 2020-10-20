
## 析构方法
当一个对象被删除或销毁时，Python解释器会自动调用__del__()方法，也就是析构方法  
当进程结束（Process finished with exit code 0）时：自动执行__del__()方法  

```Python
class Animal:
    def __init__(self, name):
        self.name = name
        print('__init__方法被调用')
        print('%s对象被创建' % self.name)
    def __del__(self):
        print('__del__方法被调用')
        print('%s对象被销毁' % self.name)

cat = Animal('小花')
del cat  # 手动删除对象，调用__del__方法
dog = Animal('旺财')
input('程序还没被执行完，输入结束：')
```
运行结果：
```
__init__方法被调用
小花对象被创建
__del__方法被调用
小花对象被销毁
__init__方法被调用
旺财对象被创建
程序还没被执行完，输入结束：1
__del__方法被调用
旺财对象被销毁
```

## 单继承和多继承
继承即将多个类共有方法提取到父类中，子类仅需继承父类，不必一一实现每个方法  
定义类时：class 类名(object): 即继承超类object，(object)可省略  
继承即将 object 换为父类名称  

### 单继承
```Python
class Animals:
    def eat(self):
        print('吃饭')
    def drink(self):
        print('喝水')
class Dog(Animals):
    def wang(self):
        print('小狗汪汪叫')
class Cat(Animals):
    def miao(self):
        print('小猫喵喵叫')

d1 = Dog()
d1.eat()  # 吃饭
c1 = Cat()
c1.drink()  # 喝水
c1.miao()  # 小猫喵喵叫
```

### 多继承
```Python
class Creature:
    def evolve(self):
        print('进化')
class Human(Animals, Creature):
    pass

zhao = Human()
zhao.drink()  # 喝水
zhao.evolve()  # 进化
```
> 当多个父类中存在相同方法时，广度优先查找（不是深度优先）
```Python
class A():
    def eat(self):
        print('a.eat')
class B(A):
    def eat(self):
        print('b.eat')
class C(A):
    pass
class D(C, B):
    pass
d = D()
d.eat()  # b.eat
print(D.__mro__)  # 可以显示类的依次继承关系
# (<class '__main__.D'>, <class '__main__.C'>, <class '__main__.B'>, <class '__main__.A'>, <class 'object'>)
```
1. 执行eat( )方法时，先去 D 类中查找
2. D 类中没有，再去找其父类 C
3. C 中没有，去找和其平级的父类 B，不会先去找 C 的父类
4. 如果 B 中没有，最后去找 A；A 中没有，报错
4. 顺序为：D-C-B-A 也是继承的顺序

## 继承的传递
类传递过程中，父类又称为基类，子类又称为派生类，父类的属性和方法可以一级一级的传给子类
```Python
class GrandFather:
    def eat(self):
        print('GrandFather eat')
class Father(GrandFather):
    pass
class Son(Father):
    pass
s1 = Son()
s1.eat()  # GrandFather eat
print(Son.__mro__)
# (<class '__main__.Son'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class 'object'>)
```

## 重写父类
子类中有一个与父类相同名字的方法，子类中的方法会覆盖掉父类中的同名方法（override）

## 调用父类
* 实例化子类时，默认情况下（子类不写__init__方法），会调用父类的构造方法  
* 子类定义__init__构造方法时，不会调用父类的构造方法，也不能调用父类构造方法里的属性  
* 如果想要调用父类构造方法里的属性，需先在子类构造方法里调用父类构造方法，或用super  
    1. 父类名. \_\_init__(self, 属性1, 属性2, ……)  
    2. super. \_\_init__(属性1, 属性2, ……)  super会自动找到父类，也不用传实例对象，super会自动搜索到  
        多个父类的话，会逐一去找，直到找到为止
* super().父类方法() ：调用父类方法

```Python
class Dogs:
    def __init__(self, name, color):
        self.name = name
        self.color = color
    def bark(self):
        print('Dogs bark')
class Keji(Dogs):
    def __init__(self, name, color, age):
        # 调用父类构造函数
        Dogs.__init__(self, name, color)
        # super.__init__(name, color)  # 方法2
        # 扩展其他属性
        self.age = age
    def bark(self):
        super().bark()  # 调用父类的方法
        print('keji bark')

kj = Keji('wangwang', 'yellow', 3)
kj.bark()  # Dogs bark  keji bark
print(kj.name, kj.color, kj.age)  # wangwang yellow 3
```

## 多态
* 多态即定义时类型与运行时类型不一样（同一种行为，对于不同的子类【对象】有不同的行为表现）  
* 要实现多态，必须有两个前提：  
1. 继承：多态必须发生在子类和父类之间  
2. 重写：子类重写父类的方法  
* 多态的好处：  
1. 可以统一调用方法，不管方法内是否一样，输出各自的内容，增加灵活性  
2. 新增子类时，不用更改原代码，增加扩展性  
> 鸭子类型（duck typing）：动态类型的一种风格。Python是弱类型语言，不会检查元素类型  
一个对象有效的语义，不是由父类或接口决定，而是由当前方法和属性决定  
在鸭子类型中，关注的不是对象类型本身，而是它是如何使用的  

```Python
class Animal:
    def say_who(self):
        print('I am an animal')
class Duck(Animal):
    def say_who(self):
        print('I am a duck')
class Bird(Animal):
    def say_who(self):
        print('I am a bird')

d1 = Duck()
d1.say_who()  # I am a duck
b1 = Bird()
b1.say_who()  # I am a bird

class Person:
    def say_who(self):
        print('I am a human')
class Stu(Person):
    pass

# 统一调用方法
def common_invoke(obj):
    obj.say_who()
    pass
list_obj = [Duck(), Bird(), Stu()]  # 继承不同父类的子类
for items in list_obj:
    common_invoke(items)
    pass
# I am a duck
# I am a bird
# I am a human  不管是否继承于同一父类，只要方法名相同，就可执行
```

## 类属性和实例属性
* 类属性：能被所有类对象和实例对象访问  
    访问类属性：类名.属性名  
    类属性是所有实例对象共一份  
* 实例属性：仅能通过实例对象访问  
> 若存在相同名称类属性和实例属性的话，实例属性优先级最高

```Python
class Student:
    name = 'liming'
    def __init__(self, age):
        self.age = age

# 通过实例对象访问类属性和实例属性
lm = Student(21)
print(lm.name, lm.age)  # liming 21
lm.name = 'wanggang'  # 更改此实例对象的name
print(lm.name, lm.age)  # wanggang 21

# 通过类对象访问实例属性 无法访问
# print(Student.name, Student.age)
# type object 'Student' has no attribute 'age'

Student.name = 'zhangshua'  # 通过类对象更改类属性
zs = Student(24)
print(zs.name, zs.age)
```

## 类方法和静态方法
* 类方法：类对象所拥有的方法，需要用装饰器 @classmethod 来标识  
    第一个参数必须是类对象，一般为 cls  
    可以通过类对象、实例对象调用  
* 静态方法：类对象拥有的方法，用 @staticmethod 来标识，不需要任何参数  
    静态方法主要存放逻辑代码，不会涉及到类中方法和属性的操作，本身与类和实例对象没有交互  
    一般情况下，不会通过实例对象访问静态方法  
    静态方法中调用类属性需要通过类对象：类名.属性名
```
class People:
    country = 'china'
    @classmethod
    def get_country(cls):
        return cls.country  # 访问类属性
    @classmethod
    def change_country(cls, new_country):
        cls.country = new_country  # 在类方法中修改类属性的值
    @staticmethod
    def get_data():
        return People.country
    @staticmethod
    def sum(x, y):  # 带参数的静态方法
        return x+y

print(People.get_country())  # china 通过类对象直接引用类方法
p1 = People()
print(p1.get_country())  # china 通过实例对象访问类方法

# 通过类方法修改类属性
People.change_country('england')
print(People.get_country())  # england
p2 = People()
print(p2.get_country())  # england

print(People.get_data(), People.sum(4, 2))  # england 6
p3 = People()
print(p3.get_data())  # england

# 静态方法demo 返回当前系统时间
import time
class TimeTest:
    @staticmethod
    def get_time():
        return time.strftime('%H:%M:%S', time.localtime())
print(TimeTest.get_time())  # 17:32:38
```
