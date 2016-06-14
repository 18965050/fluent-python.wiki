## dicts和sets

### dict

![dict类图](attachment/img/3/map-class-hierarchy.png)

map中的key一定要是hashable的. 

那么, 什么是hashable呢? hashable对象在其生命周期类有一个不可变的hash值(对应`__hash()__`), 并且可以和其他对象进行比较(对应`__eq()__`). 如果两个对象相同, 则其hash值一定相同. 

```python
>>> a = dict(one=1, two=2, three=3)
>>> b = {'one': 1, 'two': 2, 'three': 3}
>>> c = dict(zip(['one', 'two', 'three'], [1, 2, 3]))
>>> d = dict([('two', 2), ('one', 1), ('three', 3)])
>>> e = dict({'three': 3, 'one': 1, 'two': 2})
>>> a == b == c == d == e
True
```

#### dict comprehension
`{key:value for key, value in seq}`

#### dict通用方法

![通用dict方法-1](attachment/img/3/dict-common-oper-1.png)
![通用dict方法-2](attachment/img/3/dict-common-oper-2.png)

#### defaultdict
defaultdict(function_factory)构建的是一个类似dictionary的对象，其中keys的值，自行确定赋值，但是values的类型，是function_factory的类实例，而且具有默认值。比如default(int)则创建一个类似dictionary对象，里面任何的values都是int的实例，而且就算是一个不存在的key, d[key] 也有一个默认值，这个默认值是int()的默认值0.
```python
import collections
s = [('yellow', 1), ('blue', 2), ('yellow', 3), ('blue', 4), ('red', 1)]
d = collections.defaultdict(list)
for k, v in s:
    d[k].append(v)
list(d.items())
```

注意: function_factory只针对`__getitem()__`特殊方法触发是调用. 因此, dd[k]当k不存在时, 会调用function_factory创建默认值, 而dd.get(k)不会调用, 仍然返回None


#### dict的变种
- collections.OrderedDict: 保持dict中key的顺序为插入顺序

- collections.ChainMap: 将多个map当做一个看待. 

- collections.Counter: 对key进行记数. value的值为key出现的次数.

	```python
	>>> ct = collections.Counter('abracadabra')
	>>> ct
	Counter({'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1})
	>>> ct.update('aaaaazzz')
	>>> ct
	Counter({'a': 10, 'z': 3, 'b': 2, 'r': 2, 'c': 1, 'd': 1})
	>>> ct.most_common(2)
	[('a', 10), ('z', 3)]
	```

- collections.UserDict:　用于继承

#### 不可变dict
python3.3中提供了一个新类: MappingProxyType, 是对原始dict的动态镜像: 当原始dict变更时, 能看到变更,但不能通过MappingProxyType修改原始dict
```python
>>> from types import MappingProxyType
>>> d = {1: 'A'}
>>> d_proxy = MappingProxyType(d)
>>> d_proxy
mappingproxy({1: 'A'})
>>> d_proxy[1]
'A'
>>> d_proxy[2] = 'x'
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
TypeError: 'mappingproxy' object does not support item assignment
>>> d[2] = 'B'
>>> d_proxy
mappingproxy({1: 'A', 2: 'B'})
>>> d_proxy[2]
'B'
>>>
```

### set
set元素不能重复, set一定是可以hashable的, 但set本身不是hashable的(frozenset是hashable的). 

创建一个空的set, 一定要写成 `set()`, 而不是 `{}`(这个表示空的dict)

#### set comprehension
`{key for key in seq}`

![set类图](attachment/img/3/set-class-hierarchy.png)

### dict和set工作原理
dict或set内部维护一致哈希表, 这是个稀疏矩阵, 由很多单元格组成. 每个单元格称之为bucket. 每个item对应一个bucket, bucket维护则对key的引用和对value的引用. 一般来说, Python要求哈希表中至少有1/3空闲的bucket, 如果太挤的话, 将会哈希表拷贝到更大的新空间中

值相同的对象, 它们的哈希一定相同. 哈希算法要求尽可能的分散item在哈希表上的位置. 

![dict中检索item](attachment/img/3/retrieve-item-from-dict.png)

dict工作原理
- key一定是hashable对象, 满足如下要求:
	- 通过 `__hash()__`支持hash()函数调用, 且多次调用返回值相同(幂等)
	- 通过 `__eq()__`支持比较运算
	- 值相同的对象, 它们的哈希一定相同.
	- 用户定义的hashable对象, 当实现 `__eq()__`方法时, 一定要实现`__hash()__`方法

- dict会占用比较多的内存: 因为需要维护稀疏哈希表

- key查询很快速

- key顺序依赖插入顺序

- 往dict中添加item会变更现有key的排序

