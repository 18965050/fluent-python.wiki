## Iterables, iterators和generators

### iterator协议
- 检测是否实现了`__iter__()`方法
- 如果没有实现的话, 再看是否实现了`__getitem()__`方法
- 如果都没有实现, 抛出TypeError异常

### Iterable和Iterator
- iterable指的是对象可迭代,一般实现`__iter__()`方法
- iterator指的是被隐藏起来的iterator对象,实现了`__next__()`和`__iter__()`方法,并且`__iter__()`返回self, `__next()__`返回下一个元素或当没有更多元素时抛出StopIteration

![iterable和iterator关系](attachment/img/10/iterable-iterator.png)

下面我们看个例子:
```python
#sequence.py, 使用__getitem__实现可迭代对象
import re
import reprlib

RE_WORD = re.compile('\w+')


class Sentence:

    def __init__(self, text):
        self.text = text
        self.words = RE_WORD.findall(text)  # <1>

    def __getitem__(self, index):
        return self.words[index]  # <2>

    def __len__(self, index):  # <3>
        return len(self.words)

    def __repr__(self):
        return 'Sentence(%s)' % reprlib.repr(self.text)  # <4>

#sequence_iter.py, 使用__iter__实现可迭代对象
import re
import reprlib

RE_WORD = re.compile('\w+')


class Sentence:

    def __init__(self, text):
        self.text = text
        self.words = RE_WORD.findall(text)

    def __repr__(self):
        return 'Sentence(%s)' % reprlib.repr(self.text)

    def __iter__(self):  # <1>
        return SentenceIterator(self.words)  # <2>


class SentenceIterator:

    def __init__(self, words):
        self.words = words  # <3>
        self.index = 0  # <4>

    def __next__(self):
        try:
            word = self.words[self.index]  # <5>
        except IndexError:
            raise StopIteration()  # <6>
        self.index += 1  # <7>
        return word  # <8>

    def __iter__(self):  # <9>
        return self

```

### generator
上面的例子如果要使用generator, 可以写成:
```python
import re
import reprlib

RE_WORD = re.compile('\w+')


class Sentence:

    def __init__(self, text):
        self.text = text
        self.words = RE_WORD.findall(text)

    def __repr__(self):
        return 'Sentence(%s)' % reprlib.repr(self.text)

    def __iter__(self):
        for word in self.words:  # <1>
            yield word  # <2>
        return  # <3>
```

generator函数区别于普通函数在于其有yield关键字. 

使用generator expression替代list comprehension. list comprehension对于大对象存在内存占用很大的情况, 这种情况下, 使用generator expression(用小括号替代中括号)会生成一个generator对象, 不会占用很大的内存使用. 

### yield from
yield from用在iterable对象上, 省去了一次循环迭代
```python
#不使用yield from
>>> def chain(*iterables):
... for it in iterables:
... for i in it:
... yield i
...
>>> s = 'ABC'
>>> t = tuple(range(3))
>>> list(chain(s, t))
['A', 'B', 'C', 0, 1, 2]

#使用yield from
>>> def chain(*iterables):
... for i in iterables:
... yield from i
...
>>> list(chain(s, t))
['A', 'B', 'C', 0, 1, 2]
```

## Context Manager和else语句

### else语句
- for循环中的else: for循环结束时运行else. 如果在循环中通过break跳出循环不走else
- while循环的else: 同for循环else
- try语句的else: 当try语句块没有抛出异常. 

### with语句
with语句是用于简化try/finally语句块. 其对应的两个特殊方法是`__enter()__`和`__exit()__`

### contenxtlib模块

### @contextmanager装饰器
在此装饰器中, yield之前的内容放入`__enter()__`中, yield之后的内容放入`__exit()__`中
