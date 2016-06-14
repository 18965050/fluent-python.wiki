## 作为一等公民的函数

函数在python中是作为一等公民的, 其对应的类型为 `function`
```python
>>> def factorial(n):
... '''returns n!'''
... return 1 if n < 2 else n * factorial(n-1)
...
>>> factorial(42)
1405006117752879898543142606244511569936384000000000
>>> factorial.__doc__
'returns n!'
>>> type(factorial)
<class 'function'>
```

### higher-order函数
higher-order函数指的是函数参数可以是其他函数的函数, 比如map, filter, reduce 和 apply等等. 

apply()函数在python3中已经被废弃了, 因为apply(fn, args, kwargs)可以直接写成fn(*args, **keywords). 

filter(), map()函数在python3中还存在, 但已经逐渐被list comprehension或generator替代了
```python
>>> list(map(fact, range(6)))
[1, 1, 2, 6, 24, 120]
>>> [fact(n) for n in range(6)]
[1, 1, 2, 6, 24, 120]
>>> list(map(factorial, filter(lambda n: n % 2, range(6))))
[1, 6, 120]
>>> [factorial(n) for n in range(6) if n % 2]
[1, 6, 120]
>>>
```

### 匿名函数
Python中的匿名函数要求只能使用表达式, 这点和Java或JS不同. 
```python
>>> fruits = ['strawberry', 'fig', 'apple', 'cherry', 'raspberry', 'banana']
>>> sorted(fruits, key=lambda word: word[::-1])
['banana', 'apple', 'fig', 'raspberry', 'strawberry', 'cherry']
```

### 7种可被callable()的函数
- 用户定义函数: 包括lambda函数
- Build-in函数: 比如len() 或time.strftime()
- Build-in方法: 比如dict.get()
- 方法: 定义在类中的函数
- 类(class): 通过`__new()__`构建类实例, 通过`__init()__`初始化
- 实例(instance): 如果类定义了`__call()__`方法. 
- 生成器函数(generator)

### 函数的一些属性
![函数属性](attachment/img/5/function-attributes.png)

### 位置参数和keyword参数
keyword-only参数可以通过放在`*`后面, 这样实参只能通过关键词赋值给形参

### 函数注解(注意: 不是decorator)
Python3支持对函数参数和返回值的注解
```python
def clip(text:str, max_len:'int > 0'=80) -> str:
	"""Return text clipped at the last space before or after max_len
	"""
	...
```

注解被保存在函数的`__annotation__`属性中. 

### 支持函数式编程的包
#### operator模块
operator模块提供了一下有用的方法, 比如:
- 各种运算和比较操作 
- itemgetter: 获取序列元素
- attrgetter: 获取对象属性
- methodcaller: 根据方法名称返回方法对象

#### functools模块
- reduce: reduce操作
- partial: 用于减少函数参数.

	```python
	>>> from operator import mul
	>>> from functools import partial
	>>> triple = partial(mul, 3)
	>>> triple(7)
	21
	>>> list(map(triple, range(1, 10)))
	[3, 6, 9, 12, 15, 18, 21, 24, 27]
	```