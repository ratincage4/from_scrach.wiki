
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


## 继承的传递
## 重写父类
## 调用父类
## 多态
## 类属性和实例属性
## 类方法和静态方法