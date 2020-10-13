流程控制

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
```Python
index = 1
while index <= 100:
    print(index)
    index += 1
    pass
```
输出1~100
