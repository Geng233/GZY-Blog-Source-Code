---
title: 07 用户输入与while循环
date: 2026-12-27
tags:
 - Python
categories: Python编程：从入门到实践
---

Chapter 7 —— 用户输入与while循环

# input()函数的工作原理

input()接受一个参数，要向用户显示的提示
使用int()接受一个数值

```python
name = input('please enter your name:\n')
print(name)

age = input('please enter your age:\n')
print(age)
age = int(age)
print(age)
```

# while循环

在条件表达式中退出循环，包括使用标志

```
flag = True
```

或是使用break语句，退出整个循环

continue语句，返回循环开头继续循环

# 使用while语句循环处理列表和字典

for语句是个有效的遍历方式，但是不应在其中修改

比如去除特定对象

```python
animals = ['dog', 'cat', 'horse', 'cat', 'cat', 'horse', 'horse']
print(animals)
animals.remove('cat')
print(animals)
while 'cat' in animals:
    animals.remove('cat')
print(animals)
```



