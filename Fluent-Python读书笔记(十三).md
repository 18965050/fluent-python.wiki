## 动态attributes和properties

attributes指的是类当中的属性和方法, properties可以用访问方法(getter/setter)来取代类中的公共attributes

`__getattr()__`: 当一个实例属性(而不是类属性或父类属性)不存在时触发

### `__new(cls, ...)__`
对应类对象创建的实际流程应该为:
```python
# pseudo-code for object construction
def object_maker(the_class, some_arg):
	new_object = the_class.__new__(some_arg)		# 先调用__new__创建实例对象
	if isinstance(new_object, the_class):			#判断实例对应的类是否为the_class
		the_class.__init__(new_object, some_arg)	#调用__init__进行初始化
	return new_object
```

### shelve模块
shelve模块，可以提供一些简单的数据操作他和python中的dbm很相似。区别如下：都是以键值对的形式保存数据，不过在shelve模块中，key必须为字符串，而值可以是python所支持的数据类型。在dbm模块中，键值对都必须为字符串类型。

### `@property`
property实际上是个类
```python
property(fget=None, fset=None, fdel=None, doc=None)
```

### 类中的特殊属性
- `__class__`: 实例对应的类

- `__dict__`: 类和实例都可以有这个属性, 用于存储所有可写的属性. 如果类有`__slot__`属性, 则实例可能不会有`__dict__`属性

- `__slot__`: 类才有的属性. 如果`__slot__`中没有`__dict__`, 则实例对象不会有`__dict__`属性

- `dir([object])`: 显示对象的大多数属性. 

- `getattr(object, name[, default])`: Gets the attribute identified by the name string from the object. This may fetch an attribute from the object’s class or from a superclass. If no such attribute exists,getattr raises AttributeError or returns the default value, if given.

- `hasattr(object, name)`: Returns True if the named attribute exists in the object, or can be somehow fetched through it (by inheritance, for example). The documentation explains: “This is implemented by calling getattr(object, name) and seeing whether it raises an AttributeError or not.”

- `setattr(object, name, value)`: Assigns the value to the named attribute of object, if the object allows it. This may create a new attribute or overwrite an existing one.

- `vars([object])`: Returns the `__dict__` of object; vars can’t deal with instances of classes that define `__slots__` and don’t have a `__dict__` (contrast with dir, which handles such instances). Without an argument, vars() does the same as locals(): returns a dict representing the local scope.

- `__delattr__(self, name)`: Always called when there is an attempt to delete an attribute using the del statement; e.g. del obj.attr triggers `Class.__delattr__(obj, 'attr')`.

- `__dir__(self)`: Called when dir is invoked on the object, to provide a listing of attributes; e.g. `dir(obj) ` triggers `Class.__dir__(obj)`.

- `__getattr__(self, name)`: Called only when an attempt to retrieve the named attribute fails, after the obj, Class and its superclasses are searched. The expressions `obj.no_such_attr`, `getattr(obj, 'no_such_attr')` and `hasattr(obj, 'no_such_attr')` may trigger `Class.__getattr__(obj, 'no_such_attr')`, but only if an attribute by that name cannot be found in obj or in Class and its superclasses.

- `__getattribute__(self, name)`: Always called when there is an attempt to retrieve the named attribute, except when the attribute sought is a special attribute or method. Dot notation and the `getattr` and `hasattr` built-ins trigger this method. `__getattr__` is only invoked after`__gatattribute__`, and only when `__gatattribute__` raises AttributeError. To retrieve attributes of the instance obj without triggering an infinite recursion, implementations of `__getattribute__` should use `super().__getattribute__(obj, name)`.

- `__setattr__(self, name, value)`: Always called when there is an attempt to set the named attribute. Dot notation and the settattr built-in trigger this method; e.g. both `obj.attr = 42` and `setattr(obj, 'attr', 42)` trigger `Class.__setattr__(obj, 'attr', 42)`.