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
### (1)&emsp;安全访问操作符`?.`
&emsp;这个问号的作用真是大,倒腾在变化！！如：
```Kotlin
        var variable1: String? = null
        var variable2 = variable1?.length ?: -1
        println("variable2 -> ${variable2}")
```
&emsp;输出
```text
        variable2 -> -1
```
&emsp;这里说下Elvis 操作符` ?. ?: `,类似于java的` ? : `三目运算符。（`?.`后面为对应对象的方法或属性),作用如：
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
### (2) 就是要浪
&emsp;我就是不想判断，就是想用，怎么办？如下示例：
```Kotlin
        var variable3: String? = null
        println("variable3 is ${variable3.length}")
```
&emsp;这是会提示我们一个错误：`Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type String?`,浪不起来了？

&emsp;引入一个新的修饰符`!!`,当时我看到这两个感叹号这是，心中万马奔腾呀，我开发android等到现在还没看过（是我太low的）,走起：
```Kotlin
        var variable3: String? = null
        var variable4: String = "我不可以为空的"
        println("variable4 is ${variable4!!.length}")
        println("variable3 is ${variable3!!.length}")
```
&emsp;输出：
```Kotlin
        variable4 is 7
        
        kotlin.KotlinNullPointerException
        at chall.dev.kotlindemo.ExampleUnitTest.addition_isCorrect(ExampleUnitTest.kt:90)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:50)
        at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
        at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:47)
        at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
        at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:325)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:78)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:57)
        at org.junit.runners.ParentRunner$3.run(ParentRunner.java:290)
        at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:71)
        at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:288)
        at org.junit.runners.ParentRunner.access$000(ParentRunner.java:58)
        at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:268)
        at org.junit.runners.ParentRunner.run(ParentRunner.java:363)
        at org.junit.runner.JUnitCore.run(JUnitCore.java:137)
        at com.intellij.junit4.JUnit4IdeaTestRunner.startRunnerWithArgs(JUnit4IdeaTestRunner.java:117)
        at com.intellij.junit4.JUnit4IdeaTestRunner.startRunnerWithArgs(JUnit4IdeaTestRunner.java:42)
        at com.intellij.rt.execution.junit.JUnitStarter.prepareStreamsAndStart(JUnitStarter.java:262)
        at com.intellij.rt.execution.junit.JUnitStarter.main(JUnitStarter.java:84)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at com.intellij.rt.execution.application.AppMain.main(AppMain.java:147)
```
&emsp;果然好使，运行起来了，非空的`variable4`输出了，but，`variable3`挂了：`kotlin.KotlinNullPointerException`,那它的作用是啥？
### &emsp;`!!`作用是：如果使用其的变量为空，抛出空指针异常。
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
## 4.类型转换
&emsp;今天看到个类型转换的处理,**`as?`**,如下：
```Kotlin
    var variable4: String = "我不可以为空的"
    val aInt: Int = variable4 as Int
    println("aInt is $aInt")
```
&emsp;编译报错：`java.lang.ClassCastException: java.lang.String cannot be cast to java.lang.Integer`，我们修改下：
```Kotlin
    var variable4: String = "我不可以为空的"
    val aInt: Int? = variable4 as? Int
    println("aInt is $aInt")
```
&emsp;输出：
```Kotlin
    aInt is null
```
&emsp;编译通过了，转换后返回的是空。这里解释下：

&emsp;**首先,`as?`转换失败后返回空，不会报错；其次，由于可能返回空，就决定了接收的变量允许为空，`val aInt: Int?`**

补充：2017/6/28 10:40
## 5.空处理委托
&emsp;使用`by Delegates.notNull`，进行空异常抛出,详见下一节。
