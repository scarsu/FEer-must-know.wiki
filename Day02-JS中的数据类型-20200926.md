## 7种基本类型

- null
- undefined
- number
- string
- boolean
- symbol
- bigint

## 1种复杂(引用)类型

- object

## 内置对象

Array、Boolean、Date、Function、Math、Number、Object、RegExp、String

各种错误类对象，包括Error、EvalError、RangeError、ReferenceError、SyntaxError和TypeError

宿主对象，如浏览器环境Window，Document，Element，form，image



## 原始类型和复杂类型区别

|          | 原始类型 | 复杂类型                 |
| -------- | -------- | ------------------------ |
| 内存分配 | 栈       | 堆（引用地址存储在栈中） |
| 访问     | 按值访问 | 按引用访问               |
| 赋值     | 传递值   | 传递引用地址             |





## 数据类型判断

![JS类型判断](https://scarsu.oss-cn-shanghai.aliyuncs.com/picgo20200926175136.png)







## Boolean类型的隐式转换：truthy falsy



**只有这几种值转换为Boolean类型后为false：**

Boolean(undefined) // false

Boolean(null) // false 

Boolean(0) // false 

Boolean(NaN) // false 

Boolean('') // false

Boolean() // false

Boolean(false) // false



**其他的数据类型，包括对象类型/引用类型，转换为Boolean类型后都是true：**

Boolean([]); //true

Boolean({}); //true

......

## **Number类型转换**

Number(undefined)  // NaN
Number(NaN)  // NaN
Number({})  // NaN

Number(null)  // 0
Number(0)  // 0
Number('')  // 0
Number([])  // 0



## == 弱相等的隐式转换

两边数据类型不相等时，遵循以下原则

- null==undefined
- **NaN和任何比较都是false，包括自己**

- 字符串---->数字（转换为Number再比较）

- boolean--->数字（转换为Number再比较）

- 对象-------->原始值（先根据对象的**valueOf()**方法返回数字，没有则根据**toString()**方法返回字符串，再转换为数字，没有则跑出类型错误异常）

- 数组--------->原始值 （调用**toString()**方法返回字符串，字符串再转成数字）