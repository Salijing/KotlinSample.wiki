### 1.数值类型如下：
<table>
<tr><td>Type</td><td>Bit width</td></tr>
<tr><td>Double</td><td>64</td></tr>
<tr><td>Float</td><td>32</td></tr>
<tr><td>Long</td><td>64</td></tr>
<tr><td>Int</td><td>32</td></tr>
<tr><td>Short</td><td>16</td></tr>
<tr><td>Byte</td><td>8</td></tr>
</table>

数值是不可以隐性转化的，可以通过转化操作符进行操作：
```Kotlin
var int1 :Int = 1
var float1:Float= int1.toFloat()
```

数值直接可以通过下划线`_`进行分割，已达到易读的效果,如：
```Kotlin
var int2 :Int = 2_1_4_1
println("int2 is $int2")
```
输出
```text
int2 is 2141
```

### 2.字符
使用关键字`Char`指定类型，通过单引号引用，不可以当作数字使用（可以显示转化），如“
```Kotlin
var char1 :Char='c'
println("char1 is $char1.toInt is ${char1.toInt()}")
```
输出
```text
char1 is c.toInt is 99
```

### 3.布尔值
使用关键字`Boolean`指定类型，值为`ture`或`false`,如
```Kotlin
var boolean1: Boolean = true
```

### 4.数组
通过关键字`Array<T>`指定类型
1) 使用`arrayOf<T>(...)`生成数组，如：
```Kotlin
var array1 :Array<String> = arrayOf<String>("0","1","2")
```
2) 使用`arrayOfNulls<T>(size)` 生成`null`数组。如：
```Kotlin
var array2: Array<Int?> = arrayOfNulls<Int>(5)
println("array2-0 is ${array2[0]}")
```
输出
```text
array2-0 is null
```
