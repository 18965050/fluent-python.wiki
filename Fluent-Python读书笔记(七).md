## 对象引用, 可变性和生命周期

### `==`和`is`
`==`和`is`代表的是相等性(equality)和相同性(identity)的问题. 
`==`运算符比较两个值是否相同, `is`比较引用的是否为同一个对象. `is`运算比较`==`要快, 这是由于`is`不存在覆写(override)情况. `==`实际上会调用`__eq()__`特殊方法. 

`==`比较为True, 不一定`is`比较为True; 同样, `is`为True, 不一定`==`为True
```python
>>> t1 = (1, 2, [30, 40])
>>> t2 = (1, 2, [30, 40])
>>> t1 == t2
True
>>> id(t1[-1])
4302515784
>>> t1[-1].append(99)
>>> t1
(1, 2, [30, 40, 99])
>>> id(t1[-1])          #id不变, identity为True
4302515784
>>> t1 == t2           # equality为False
False
```

### 拷贝默认都是浅拷贝(Shadow Copy)
请仔细研究下面的代码.
```python
l1 = [3, [66, 55, 44], (7, 8, 9)]
l2 = list(l1) # 浅拷贝
l1.append(100) # l1添加元素不会影响l2
l1[1].remove(55) 
print('l1:', l1)
print('l2:', l2)
l2[1] += [33, 22] # l2[1]为list对象, 直接引用
l2[2] += (10, 11) # l2[2]为tuple对象, +=运算返回新的tuple
print('l1:', l1)
print('l2:', l2)
```

![浅拷贝](attachment/img/7/shadow-cpoy.png)

### 深拷贝
使用copy.deepcopy(). 

浅拷贝和深拷贝可通过自定义`__copy()__`或`__deepcopy__()`来实现

### 参数引用
由于函数或方法中的参数是引用传参, **因此不要用可变对象作为默认对象**. 比如如果用list作为默认参数, 应该赋默认值None, 而不是[]

### del和垃圾回收
del命令删除的是变量名称, 而不是对象. Python中的垃圾回收采用的是引用计数的算法. 
```python
>>> import weakref
>>> s1 = {1, 2, 3}
>>> s2 = s1
>>> def bye():
... print('Gone with the wind...')
...
>>> ender = weakref.finalize(s1, bye)
>>> ender.alive
True
>>> del s1
>>> ender.alive
True
>>> s2 = 'spam'
Gone with the wind...
>>> ender.alive
False
```

### 弱引用(weak reference)
弱引用不会添加对对象的引用计数. weakref模块