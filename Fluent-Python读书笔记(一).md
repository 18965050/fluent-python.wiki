## Python 数据模型

以 Pythonic 的思考来学习Python

python doctest运行的两种方式:
- python代码中加入:

	```python
	if __name__ == "__main__":
	    import doctest
	    doctest.testmod()
	```

- % python -m doctest [-v] <python-file>

special method(magic method): python 内部有很多以`__`开头和结尾的函数, 称之为特殊(魔术)函数. 这些函数在进行比如:
- 迭代操作
- 集合操作
- 运算符重载
- 函数或方法调用
- 对象创建和销毁
- 字符串表示和格式化
- 上下文管理(with语句)

等方面发挥着特殊的作用. 

作为自定义类型的bool值: Python有bool值定义, True或False. 判断某个对象的bool表示, 是先看此对象是否定义 `__bool()__` 特殊函数, 没定义的情况下根据 `__len()__` 特殊函数判断. 

![特殊方法-1](attachment/img/1/special-method-1.png)

![特殊方法-2](attachment/img/1/special-method-2.png)
