# python基础1

[TOC]

## 1. 变量、字符编码
**变量声明**
- [变量名] = [变量值]
- 变量名只能是 字母、数字或下划线的任意组合
- 变量名的第一个字符不能是数字
- 保留字不能做变量名

字符编码
3.x默认Unicode编码，2.x默认ASCII编码，如果要使用Unicode，在文件头加入指定编码
``` python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
  
print "你好，世界"
```

## 2. 注释
单行注释 #被注释内容
多行注释 '''被注释内容'''

## 3. 输入
2.x下面用raw_input()，
> name = raw_ input(’提示信息‘)

3.x用input()
> name =  input(’提示信息‘)

要隐藏输入，可以用getpass（）
``` python
import getpass
pwd = getpass.getpass('请输入密码')
```


## 数据类型初识
### 数字 
int 	整形，长度=系统位数，32位系统为32位，64位系统为64位
long 	长整型，长度不限，受制于系统内存
float	浮点型，8byte
complex	复数，一般形式为 x+yj，x为实数部分，y为虚数部分
**小数字池**  -5~257

### 布尔值
ture 或者 false 
0 或者1

### 字符串



## 1.  列表、元组

### 列表	
names[‘Susie’,‘King’,'Alex','Bob','Eric']
下标从0开始

**切片**
name[1,3]	#取下标1至下标4之间的数字，包括1，不包括4
names[1:-1]	 #取下标1至-1的值，不包括-1
names[:3] 	#如果是从头开始取，0可以忽略，从0~2
names[3:] 	#如果想取最后一个，必须不能写-1，只能这么写
names[3:] #如果想取最后一个，必须不能写-1，只能这么写

**追加**
  names.append(‘新元素’)		#在列表最后增加

**插入**
names.insert(2,"Alex前面插入")		#在相应下标位置插入

**修改**
names[2]="换人"			#修改相应下标的元素

**删除**
del names[0]		#删除相应下标的元素
names.remove['Alex']	#删除指定元素


**扩展**
b=[1,2,3]
names.extend(b)		#列表b附加到names后面

**拷贝**
names2 = names.copy()	#

**统计**
names.count()		#返回列表中总的元素数目

**排序、反转**
names.sort()		#把列表中的元素进行排序
names.reverse()		#把列表中的元素反转

**获取下标**
names.index('Alex')		#返回第一个‘Alex’的下标

##元组
元组用圆括号括起来	fruit = ( 'apple', 'orange', 'banana' )
如果有一个元素，括号内加一个逗号 	user( 'king', )
元组是一种只读的列表，不可修改，只有count和index方法。


