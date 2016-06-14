## 序列的破解, 哈希和切片

### protocol和duck type
和Java等语言使用Protocol作为规则: 比如判断某个类是否具有某个接口功能, 需要实现此接口. Python中采用的是duck type判断. 比如对于迭代协议(iterable protocol)只需要判断是否实现了`__getitem()__`方法即可. 

`_getattr()__`用在当某个属性不在类实例中. 

## 接口: 从协议到ABCs
在Python中, 所谓的协议(Protocol)就可以看做是接口. python遵循的是duck type
比如如下的序列UML类图:
![interface-as-protocol](attachment/img/9/sequence-class-hierarchy.png)

可看做实现了Container, Iterable, Sized接口

但协议作为接口存在另一个问题: 不能解决 isinstance(), issubclass()等用于判断某个对象或类类型的问题. 

### collections.abc
![collections.abc-in-python3.4](attachment/img/9/collections-abc.png)

定义一个抽象类的方法:
- 继承`abc.ABC`. 在Python3.4之后的版本使用

	```python
	import abc
	class Tombola(abc.ABC):

		@abc.abstractmethod
		def load(self, iterable):
		"""Add items from an iterable."""
	```

- 使用`metaclass=abc.ABCMeta`. Python3的版本均可用

	```python
	class Tombola(metaclass=abc.ABCMeta):
		# ...
	```

- 使用`__metaclass__`属性

	```python
	class Tombola(object): # this is Python 2!!!
		__metaclass__ = abc.ABCMeta
		# ...
	```

abc模块除了提供有@abstractmethod之外, 还有@abstractstaticmethod, @abstractclassmethod, @abstractproperty等函数装饰器. 但这几个在Python3.3之后均已废弃, 因为可以通过@abstractmethod结合 @staticmethod, @classmethod, @property等实现. 

### 使用register方法
```python
Sequence.register(tuple)			#将Sequence作为tuple基类
Sequence.register(str)				#将Sequence作为str基类
Sequence.register(range)			#将Sequence作为range基类
Sequence.register(memoryview)		#将Sequence作为memoryview基类
```

`__subclasshook__()`: 用于isinstance()和issubclass()方法判断

## 接口: 优点和缺点

### 直接继承build-in类型的问题
```python
>>> class DoppelDict(dict):
... def __setitem__(self, key, value):
... super().__setitem__(key, [value] * 2) #
...
>>> dd = DoppelDict(one=1) #__setitem__未被调用
>>> dd
{'one': 1}
>>> dd['two'] = 2 #
>>> dd
{'one': 1, 'two': [2, 2]}
>>> dd.update(three=3) #__setitem__未被调用
>>> dd
{'three': 3, 'one': 1, 'two': [2, 2]}
```

但如果继承自UserDict等, 不存在此问题
```python
>>> import collections
>>>
>>> class DoppelDict2(collections.UserDict):
... def __setitem__(self, key, value):
... super().__setitem__(key, [value] * 2)
...
>>> dd = DoppelDict2(one=1)
>>> dd
{'one': [1, 1]}
>>> dd['two'] = 2
>>> dd
{'two': [2, 2], 'one': [1, 1]}
>>> dd.update(three=3)
>>> dd
{'two': [2, 2], 'three': [3, 3], 'one': [1, 1]}
>>>
>>> class AnswerDict2(collections.UserDict):
... def __getitem__(self, key):
... return 42
...
>>> ad = AnswerDict2(a='foo')
>>> ad['a']
42
>>> d = {}
>>> d.update(ad)
>>> d['a']
42
>>> d
{'a': 42}
```

### 多重继承和MRO(C3)
Tkinter Text Widget调用图:
![mro](attachment/img/9/tkinter-text-widget-mro.png)


## 操作符重载

### 操作符重载的一些限制
- 不能对build-in类型重载操作符
- 只能重载已存在的操作符, 不能创建新的操作符
- 有些操作符不能重载. 比如is, and, or, not

### 一元操作符
- `__neg__`: 负号
- `__pos__`:　正号
- `__invert__`: 取反
- `__abs__`: 绝对值

![a+b的流程](attachment/img/9/a_plus_b_workflow.png)

![操作符重载](attachment/img/9/operator-overload.png)

### 比较符重载
