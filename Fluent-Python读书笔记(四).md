## 文本和字节

**<font color='red'>本章绝大部分内容介绍unicode, 本地化和国际化相关的内容. 平常不太用到, 因此没有细看. </font>**


Python3中默认的字符编码为unicode, 对应python2中的unicode对象. 而不是python2中的原生字节对象. 

将字符转换为字节, 使用encode()方法; 反之, 使用decode()方法. 

python3引入了两个字节序列:不可变的序列bytes和可变的序列bytearray

### unicode 正规化(Normalization)
```python
>>> s1 = 'café'
>>> s2 = 'cafe\u0301'
>>> s1, s2
('café', 'café')
>>> len(s1), len(s2)
(4, 5)
>>> s1 == s2
False
```

s1和s2代表的是相同的字符串, 但长度不一致, 也不相同. Python中的unicodedata.normalize()方法可将unicode正规化. 此方法的第一个参数有是个可选值: 'NFC', 'NFD','NFKC' 和 'NFKD'.NFC表示压缩到最短, NFD表示解压缩.

```python
>>> from unicodedata import normalize
>>> s1 = 'café' # composed "e" with acute accent
>>> s2 = 'cafe\u0301' # decomposed "e" and acute accent
>>> len(s1), len(s2)
(4, 5)
>>> len(normalize('NFC', s1)), len(normalize('NFC', s2))
(4, 4)
>>> len(normalize('NFD', s1)), len(normalize('NFD', s2))
(5, 5)
>>> normalize('NFC', s1) == normalize('NFC', s2)
True
>>> normalize('NFD', s1) == normalize('NFD', s2)
True
```

有一些字符经过NFC正规化会变成另外的字符, 比如电阻符号Ω和希腊字母Ω
```python
>>> from unicodedata import normalize, name
>>> ohm = '\u2126'
>>> name(ohm)
'OHM SIGN'
>>> ohm_c = normalize('NFC', ohm)
>>> name(ohm_c)
'GREEK CAPITAL LETTER OMEGA'
>>> ohm == ohm_c
False
>>> normalize('NFC', ohm) == normalize('NFC', ohm_c)
True
```

在正则匹配中, 使用byte匹配和str匹配时不一样的. byte正则只能匹配到ASCII字符, 而str正则可以匹配unicode字符. 

要处理文件或路径中的byte和str序列, 可使用
- os.fsencode(filename): 如果文件名为str, 则使用sys.getfilesystemencoding()进行编码; 否则, 文件名不变

- os.fsdecode(filename): 如果文件名为byte, 则使用sys.getfilesystemencoding()进行解码; 否则, 文件名不变