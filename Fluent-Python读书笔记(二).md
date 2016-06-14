## 数组

Python的内建序列, 如果按类型分,可分为:
- 容器型序列(Container Sequence): list, tuple 和 collections.deque. 元素可以是不同类型
- 扁平序列(Flat Sequence): str, bytes, bytearray, memoryview 和 array.array,  只能存储基本类型

如果按是否可变, 可分为:
- 可变序列: list, bytearray, array.array, collections.deque 和 memoryview
- 不可变序列:tuple, str 和 bytes

![collections类图](attachment/img/2/sequence-class-hierarchy.png)

### List Comprehension和Generator 表达式
generator 表达式更能减少内存使用, 因为其使用的是iterator协议, 一个一个产生输出. generator表达式和comprehension表达式一致, 除了使用()而不是[]

### tuple: 不仅仅是不可变list
tuple中的元素是按照顺序存储的. tuple可以pack和unpack. 当使用tuple unpack给多个变量赋值时, 不需要的变量可使用 `_` 表示(dummy var)

在函数定义中, 还可以使用 `*` 代表tuple对象

### collections.namedtuple
collections.namedtuple是一个工厂方法, 用于创建有字段(field)的tuple
```python
>>> from collections import namedtuple
>>> City = namedtuple('City', 'name country population coordinates')
>>> tokyo = City('Tokyo', 'JP', 36.933, (35.689722, 139.691667))
>>> tokyo
City(name='Tokyo', country='JP', population=36.933, coordinates=(35.689722, 139.691667))
>>> tokyo.population
36.933
>>> tokyo.coordinates
(35.689722, 139.691667)
>>> tokyo[1]
'JP'
```

namedtuple字段存储在 `_fields` 属性中. 

一些list和tuple都可使用的方法:

![list和tuple共有方法-1](attachment/img/2/list-tuple-method-1.png)
![list和tuple共有方法-2](attachment/img/2/list-tuple-method-2.png)

### 切片
```python
>>> l = [10, 20, 30, 40, 50, 60]
>>> l[:2] # split at 2
[10, 20]
>>> l[2:]
[30, 40, 50, 60]
>>> l[:3] # split at 3
[10, 20, 30]
>>> l[::2] 
[10,30,50]
>>> l[::-1] 
[60,50,40,30,20,10]
```

### 加号(+)和乘号(*)运算符
注意下面两个代码的输出
```python
board = [['_'] * 3 for i in range(3)]
board[1][2] = 'X'
print(board)

#输出
[['_', '_', '_'], ['_', '_', 'X'], ['_', '_', '_']]		#这段代码相当于

board = []
for i in range(3):
	row = ['_'] * 3
	board.append(row)

weird_board = [['_'] * 3] * 3
weird_board[1][2] = 'O'
print(weird_board)

#输出
[['_', '_', 'O'], ['_', '_', 'O'], ['_', '_', 'O']]  #之所以这样, 是因为这段代码实质上等同于

row = ['_'] * 3
board = []
for i in range(3):
	board.append(row)		# 相同的row被三次插入到board中

```

### `+=` 和 `*=` 运算符
`+=`对应的是 `__iadd()__` 特殊方法, 如果没有实现的话, 会调用 `__add()__` 方法. 
```python
>>> l = [1, 2, 3]
>>> id(l)
4311953800
>>> l *= 2
>>> l
[1, 2, 3, 1, 2, 3]
>>> id(l)
4311953800
>>> t = (1, 2, 3)
>>> id(t)
4312681568
>>> t *= 2
>>> id(t)
4301348296
```

可见, 对可变类进行`*=`不会改变对象. 而对不可变类则会生成新的对象

### list.sort()和sorted()内建函数
list.sort()不会返回新的对象, 而sorted()则会. 
list.sort()和sorted()都有两个可选的关键词参数:
- key:　用于key排序的方法
- reverse: bool型变量. 升序或降序. 默认为False

### bisect模块
bisect模块提供了两个主要的函数:
- bisect: 用于对已经排序的序列进行二分搜索
- insort: 用于对已经排序的序列进行插入操作

### list不适用在哪些地方
比如说, 如果list中都是float元素且非常多, 使用array会更有效些. 因为array存放的是基本类型(primitive type), 而不是包装类型; 或者需要经常对序列进行FIFO或LIFO操作, 则deque效率更高, 因此其是个双向队列.  

#### array.array
只能存放同一元素的序列. 

#### memoryview
memoryview是个共享内存的序列类型

#### deque
collections.deque内部有个双向指针. 非常适用在从头插入或删除元素的序列(不需要移动数据).

除了deque为, Python核心库中的其他模块也实现了queue:
- queue: 用于线程间安全的数据通信
- multiprocessing: 用于进程间安全的数据通信
- asyncio: 用于管理异步通信的任务
- heapq: 提供了heappush()和heappop()方法. 
