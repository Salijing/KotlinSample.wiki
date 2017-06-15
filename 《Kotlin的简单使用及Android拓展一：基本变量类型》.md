## 1. 数值类型如下：
<table>
<tr><td>Type</td><td>Bit width</td></tr>
<tr><td>Double</td><td>64</td></tr>
<tr><td>Float</td><td>32</td></tr>
<tr><td>Long</td><td>64</td></tr>
<tr><td>Int</td><td>32</td></tr>
<tr><td>Short</td><td>16</td></tr>
<tr><td>Byte</td><td>8</td></tr>
</table>

### (1) 数值是不可以隐性转化的，可以通过转化操作符进行操作：
```Kotlin
var int1 :Int = 1
var float1:Float= int1.toFloat()
```

### (2) 数值直接可以通过下划线`_`进行分割，以达到易读的效果,如：
```Kotlin
var int2 :Int = 2_1_4_1
println("int2 is $int2")
```
输出
```text
int2 is 2141
```

## 2. 字符
使用关键字`Char`指定类型，通过单引号引用，不可以当作数字使用（可以显示转化），如“
```Kotlin
var char1 :Char='c'
println("char1 is $char1.toInt is ${char1.toInt()}")
```
输出
```text
char1 is c.toInt is 99
```

## 3. 布尔值
使用关键字`Boolean`指定类型，值为`ture`或`false`,如
```Kotlin
var boolean1: Boolean = true
```

## 4. 数组
通过关键字`Array<T>`指定类型

### (1) 使用`arrayOf<T>(...)`生成数组，如：
```Kotlin
var array1 :Array<String> = arrayOf<String>("0","1","2")
```
### (2) 使用`arrayOfNulls<T>(size)` 生成`null`数组。如：
```Kotlin
var array2: Array<Int?> = arrayOfNulls<Int>(5)
println("array2-0 is ${array2[0]}")
```
输出
```text
array2-0 is null
```
### (3) 使用`Array(Count,Method)`生成数组，如：
```Kotlin
var array3 = Array(5,{i->(i*5).toString()})
println("array3-0 is ${array3[1]}")
```
输出
```text
array3-0 is 5
```
## 5. 字符串
### (1) 使用关键字`String`指定类型，如：
```Kotlin
var string1: String = "string1"
println("string1 is $string1")
var string2 = String()
println("string2 is ${string2},length is ${string2.length}")
```
输出
```text
string1 is string1
string2 is ,length is 0
```
### (2) `String`对象的访问可以通过下标进行，如：
```Kotlin
var value = string1[0]
println("string1-0 is $value ")
```
 输出
```text
string1-0 is s
```
### (3) 原始输出

使用`"""text"""`进行修饰，输出原始的字符串内容，包括换行、转义字符等，如：
```Kotlin
var string3 = """
  haha\n\r\n\r
      haha
"""
println(string3)
```
输出
```text
  haha\n\r\n\r
      haha
```
由于各种字符串输出都支持模板表达式(`$`),那么对于原始输出可以使用模板表达式输出`$`等字符，如
```Kotlin
var string4 = """
输出 ${"$"}
"""
```
另外，其还有个彩蛋，`String.trimMargin(marginPrefix: String = "|"): String`方法(默认值`|`)。

作用是将`marginPrefix`所在行首到其之前（包括它）全部为空格时进行清除,如：
```Kotlin
println(string3.trimMargin("h"))
```
输出
```text
aha\n\r\n\r
aha
```

# 这里要注意,`Kotlin`和`java`的基本类型的重大区别：`Kotlin`的基本变量完完全全是`java`所指的对象.