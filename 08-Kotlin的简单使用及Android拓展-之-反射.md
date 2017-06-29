**这里说到反射，会始终提供符号`::`，看到它一般都是和反射有关的了**
## 1.获取类属性对象
&emsp;通过`类名 :: class`获取反射类的属性：
```Kotlin
    var testReflect = ConstructDemo::class
    println("testReflect-> simpleName:${testReflect.simpleName}")
    println("testReflect-> constructors:${testReflect.constructors}")
```
&emsp;输出：
```text
    testReflect-> simpleName:ConstructDemo
    testReflect-> constructors:[fun <init>(kotlin.Int): important.ConstructDemo, fun <init>(kotlin.Boolean): important.ConstructDemo, fun <init>(kotlin.String): important.ConstructDemo, fun <init>(kotlin.String, kotlin.Int, () -> kotlin.Unit): important.ConstructDemo]
```
&emsp;通过获取到的反射对象属性，可以获取到名称、构造函数列表、是否可继承、超类等等很多滴信息.

## 2.反射类
&emsp;通过反射类属性获取类构造函数，再通过类构造函数生成了反射类对象，之后通过该对象获取相关变量和方法：
```Kotlin
    var cons = InnerAndReflectDemo::class
    var consConstructors = cons.constructors as ArrayList;
    var consObject = consConstructors[0].call(null)
    println("test123 is " + consObject.test123)
    consObject.resetIndex(12)

    ...
 
    class InnerAndReflectDemo(context: Context?) : ViewGroup(context) {

        public var test123 = "haha"
        fun resetIndex(index: Int) {
            println("reset index is " + index)
        }
    }
```
&emsp;输出：
```text
    test123 is haha
    reset index is 12
```
&emsp;也**可以在知道构造入口时，通过`::类名`获取到构造函数，使用`invoke`直接生成反射类对象**，如：
```Kotlin
    println("test123 is " + ::InnerAndReflectDemo.invoke(null).test123)
```
&emsp;输出：
```text
    test123 is haha
```
&emsp;但是以上这种方式只适用于只有一个构造函数的类，如果多个就会报错：
```Error
Error:(27, 35) Overload resolution ambiguity:
public constructor InnerAndReflectDemo(context: Context?) defined in chall.dev.kotlindemo.InnerAndReflectDemo
public constructor InnerAndReflectDemo(i: Int) defined in chall.dev.kotlindemo.InnerAndReflectDemo
```

&emsp;另外，在使用过程中发现了另一个方法：
```Kotlin
    var exam = ReflectDemo::class
    var init = exam.createInstance()
    println("isOld -> "+init.isOld(12))

    ...

    class ReflectDemo() {
        fun isOld(age: Int): Boolean = age > 20
    }
```
&emsp;输出：
```text
    isOld -> false
```
&emsp;这里也需要注意，反射的类的构造函数有且只有一个，而且还必须是空才行，否则就给你个Error:`java.lang.Exception: Test class should have exactly one public zero-argument constructor`

## 3.函数引用
&emsp;[具体请见《Kotlin的简单使用及Android拓展-之-变量与方法》-内联](https://github.com/Salijing/KotlinSample/wiki/02-Kotlin%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E5%8F%8AAndroid%E6%8B%93%E5%B1%95-%E4%B9%8B-%E5%8F%98%E9%87%8F%E4%B8%8E%E6%96%B9%E6%B3%95)

## 4.属性
&emsp;与函数引用基本相同，不赘述了。

## 5.绑定引用
&emsp;声明叫绑定引用呢？就是**将对象的函数/变量等的引用赋给变量，第三方可以通过这个变量使用被绑的函数/变量等**，如：
```Kotlin
    var testInnerAndReflectDemo = InnerAndReflectDemo(1)
    //将对象的函数绑定到变量作为引用
    var demoFun = testInnerAndReflectDemo::resetIndex
    demoFun(1222)

    //将对象的属性/变量绑定到变量作为引用
    var demoVariable = testInnerAndReflectDemo::test123
    println(demoVariable.get())

    var values = "12345"
    var testVari = values::length
    println("$values length is ${testVari.get()}")
```
&emsp;输出：
```text
    reset index is 1222
    haha
    12345 length is 5
```
&emsp;绑定函数的引用调用时和调用方法/函数类似：`方法名(参数)`；绑定变量的引用调用时使用:`引用变量.get()`获取被绑定的变量值。



