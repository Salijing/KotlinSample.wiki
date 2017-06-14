### 1. `if`
(1)基本用法：
```Kotlin
    if(condition1){
        …
    }else if(condition2){
        …
    }else{
        …
    } 
```
(2)可用作返回表达式，返回流程结果，如：
```Kotlin
    val ifTest = if (x>0) x else 0
```
### 2. `when`
(1)基本用法：
```Kotlin
when (比对对象){
匹配对象 -> {...TODO...}
匹配对象 -> {...TODO...}
...
else -> {...TODO...}
}
```
(2)示例
```Kotlin
var intWhen1 = 1
var intWhen2 = 1
when (intWhen1 + intWhen2) {
    1 -> print("when-result : 1")
    2 -> print("when-result : 2")
    in 1..10 -> print("when-result : 1..10")
    is Int -> print("when-result : is Int")
    intWhen1*intWhen2 -> print("when-result : other")
    else -> print("when-result : else")
}
```
输出
```text
when-result : 2
```
### 3. `for`
基本用法：
```Kotlin
for (item in collection) {
print(item)
}
```
用法和java几乎都是一样的，就不做细说了。关于`in`的用法，之后会说下。

### 4. `while`
基本用法：
```Kotlin
while(Condition){
...TODO...
}
```
还有`do-while`都和java几乎一毛一样，就不说了

### 5. 关于关键字`in`
这里简单说下关于`in`的用法
(1)作为判断条件，如`if`、`while`等中使用：
```Kotlin
var in1 = 1;
if (in1 in 1..10)
    println("in1 is $in1")
```
对其转换下就明白了(就是个全闭合区间)：
```Kotlin
var in1 = 1;
if (1 <= in1 && in1 <= 10)
    println("in1 is $in1")
```
输出
```text
in1 is 1
```
(2)作为循环条件，如在`for`中使用：
```Kotlin

```
