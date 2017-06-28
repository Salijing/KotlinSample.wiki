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