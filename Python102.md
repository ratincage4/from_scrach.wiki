
## 流程控制
### 1. 选择流程
```Python
# 与电脑玩石头剪子布
import random  # 随机数模块
p = int(input("请选择：[0:石头;1:剪刀;2:布]"))
c = random.randint(0,2)
print(c)
if p==0 and c==1:
    print("You Win!")
    pass  # 空语句，跳出此条件
elif p==1 and c==2:
    print("You Win!")
    pass
elif p==2 and c==0:
    print("You Win!")
    pass
elif p==c:
    print("It's a tie")
else:  # 选配
    print("You Lose……")
```
### 2. 循环流程
* while
```Python
# 遍历1~100
index = 1
while index <= 100:
    print(index)
    index += 1
    pass
```
* for 
```Python
# range：生成一个数据集合列表，range(起始,结束,步长)
r = range(1, 24, 1)  # 左包右不包
for i in r:
    print(i, end=" ")  # 输出1~23
    pass
```
### 3.组合流程
* for...else
* while...else
```
account = "zhao"
password = "1234"
for i in range(3):
    name = input("请输入账号名：")
    pw = input("请输入密码：")
    if account == name and password ==pw:
        print("登陆成功")
        break  # else中也不会执行，while...else同理
    pass
else:
    print("账号密码错误3次，账号已锁定")
```

## break-continue
* break：退出循环，结束整个循环
```Python
r = range(1, 50, 1)
sum = 0
for i in r:
    if sum > 100:
        break  # 从1开始加，结果大于100时，退出
        pass
    sum += i
    # print(sum)  # Python根据缩进判断是否在循环体内
    # 在此处print，输出 1 3 6 10 15 ……
print(sum)  #此处只输出最后结果105
```
for...else循环体，如果for中有break，else中语句也不再执行

* continue：跳过本次循环，继续下一次循环
```Python
r2 = range(1, 50, 1)
sum2 = 0
for i in r2:
    if i%2 != 0:
        continue  # 奇数跳出本次循环，直接执行下一次循环
        pass
    sum2 += i
print(sum2)  # 600
```

## 打印九九乘法表
```Python
col, row = 1, 1
while row <= 9:
    while col <= 9:
        multi = col*row
        if col <= row:
            print("%i*%i=%i" % (col, row, multi), end=" ")  # end=" "不换行，后加一空格
        col += 1
        pass
    print()  # print为空，换行；\n，加一空行
    col = 1
    row += 1
    pass
```
输出：
```Python Console
1*1=1 
1*2=2 2*2=4 
1*3=3 2*3=6 3*3=9 
1*4=4 2*4=8 3*4=12 4*4=16 
1*5=5 2*5=10 3*5=15 4*5=20 5*5=25 
1*6=6 2*6=12 3*6=18 4*6=24 5*6=30 6*6=36 
1*7=7 2*7=14 3*7=21 4*7=28 5*7=35 6*7=42 7*7=49 
1*8=8 2*8=16 3*8=24 4*8=32 5*8=40 6*8=48 7*8=56 8*8=64 
1*9=9 2*9=18 3*9=27 4*9=36 5*9=45 6*9=54 7*9=63 8*9=72 9*9=81 
```
## 打印等腰三角形：
（n行）只需打印左边空格(n-1)个，*号(2n-1)个，换行，无需打印右边空格
```Python
rows = 1  # 行
while rows <= 5:
    spaces = rows  # 每行空格
    while spaces < 5:  # 控制打印每行空格
        print(" ", end="")
        spaces += 1
        pass
    stars = 1
    while stars <= 2*rows-1:  # 控制打印每行*号
        print("*", end="")
        stars += 1
    print()
    rows += 1
```
输出结果：
```Python Console
    *
   ***
  *****
 *******
*********
```