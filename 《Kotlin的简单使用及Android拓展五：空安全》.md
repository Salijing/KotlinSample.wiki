# Null安全是Kotlin中最令人感兴趣的特性之一
## 1.声明
&emsp;声明一个变量时，如果其可`null`,通过在类型后增加一个问号`?`，如:
```Kotlin
    var variable1: String? = null
```
&emsp;如果写成这样：
```Kotlin
    var variable1: String = null
```  
&emsp;初始化编译报错:`Null can not be a value of a non-null type Int`

## 2.使用
&emsp;在具体使用时，可以通过安全访问操作符`?`,这个问号的作用真是大啊！！如：
```Kotlin
    var variable1: String? = null
    var variable2 = variable1?.length ?: -1
        println("variable2 -> ${variable2}")
```
&emsp;输出
```text
    variable2 -> -1
```
&emsp;这里说下表达式` ?. ?: `,类似于java的` ? : `三目运算符。（`?.`后面为对应对象的方法或属性),作用如：
```Kotlin
    if(null != variable1){
        return variable1.length
    }else{
        return -1
    }
```

&emsp;`?.`也是可以单独使用的（如果使用其的变量为空，那么他返回的值就是空对象'null'）
```Kotlin
    var variable1: String? = null
    var variable2 = variable1?.length
    println("variable2 isNull -> ${variable2 == null}")
```
&emsp;输出：
```text
    variable2 isNull -> true
```
&emsp;这里有木有发现`variable2`其实可以声明是这样的`var variable2: Int? = variable1?.length`,好智能呀！
## 3.方法/函数入口
&emsp;我们可以对函数入参进行限制。**通对入参类型追加修饰符`?`，表示入参可以为空**,示例：
```Kotlin
    fun testNull(msg: String) {
        println("msg is $msg, isNull -> ${msg.isNullOrEmpty()}")
    }

    ...
    
    testNull(null)
```
&emsp;编译时就会报错：`Null can not be a value of a non-null type String`

&emsp;修改下：
```Kotlin
    fun testNull(msg: String?) {
        println("msg is $msg, isNull -> ${msg.isNullOrEmpty()}")
    }

    ...
    
    testNull(null)
```
&emsp;输出：
```Kotlin
    msg is null, isNull -> true
```
