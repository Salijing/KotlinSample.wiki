## 1.构造参数
### &emsp;(1) 主构造
 &emsp;类名后添加参数`class 类名(参数s){...}`,和java一样，生成对象时需要传入构造函数需要的参数，如:
```Kotlin
    class ConstructDemo(val name: String, var age: Int) {
        ...
    }

    ...

    var constructDemo = ConstructDemo("",0)
```
&emsp;也可以给其添加默认值，如：
```Kotlin
    class ConstructDemo(val name: String, var age: Int = 0) {
        ...
    }

    ...

    var constructDemo = ConstructDemo("")
```
&emsp;这里的默认值使用和方法/函数默认值的使用类似。说到类似有没有想到啥？参数方法:
```Kotlin
    class ConstructDemo(val name: String, var age: Int = 0, doSomething: () -> Unit) {
        ...
    }

    ...
    var constructDemo = ConstructDemo("", 0, ::sayHello)
    ...

    fun sayHello() {} 
```
###  &emsp;(2) 次构造
&emsb;以上所说的又称之为**主构造函数**（或者叫做第一构造函数），所以还有**次构造函数**,使用关键字`constructor`：
```Text
    constructor(参数列表):主构造函数{
        println("this is init!")
        ...
    }
```
&emsp;示例：
```Kotlin
    class ConstructDemo(val name: String, var age: Int = 0, doSomething: () -> Unit) {
        constructor(ii: Int) : this(String(), 1, ::sayHello) {
            println("this is constructor - Int")
        }

        constructor(bb: Boolean = false) : this(String(), 1, ::sayHello) {
            println("this is constructor - Boolean")
        }

        constructor(ss: String) : this(String(), 1, ::sayHello) {
            println("this is constructor - String")
        }
    }

    ...
        
    var const1 = ConstructDemo("",1,::sayHello)
    var const2 = ConstructDemo(1)
    var const3 = ConstructDemo()
    var const4 = ConstructDemo("")
```
&emsp;这样就实现了多构造函数。**如果有两个构造函数参数一致，比如都有默认值（不能类型），其他参数顺序类型一致或没有，就会报错**，如：
```Kotlin
    private class ConstructDemoOther {
        
        constructor(bb: Boolean = false) {
            println("this is constructor - Boolean")
        }
        
        constructor(ss: Float = 1f) {
            println("this is constructor - String")
        }
        
        constructor(i: Int, bb: Boolean = false) {
            println("this is constructor - Boolean")
        }
        
        constructor(i: Int, ss: Float = 1f) {
            println("this is constructor - String")
        }
    }
       ... 
    fun sayHello() {
        var const5 = ConstructDemoOther(1)
    }
```
&emsp;编译异常：
```text
    Error:(84, 26) Overload resolution ambiguity:
    public constructor ConstructDemoOther(i: Int, bb: Boolean = ...) defined in important.ConstructDemoOther
    public constructor ConstructDemoOther(i: Int, ss: Float = ...) defined in important.ConstructDemoOther
```
其实和方法/函数的默认值类似，需要声明清楚了，不再赘述了。

## 2.初始化
&emsp;Kotlin的类中提供了`init`方法，作为类的初始化入口,做些类的初始化工作（这是句废话T.T）,如：
```Kotlin
    class ConstructDemo(){
        init{
            println("this is init!")
            ...
        }
    }
```
### &emsp;这里注意下，生成类对象时，先是执行init然后执行constructor（当然伴随对象编译时就已经生成了，同java-static变量：编译时明确内存位置，类装载时初始化。）
## 3.数据类
###  &emsp;(1)使用关键字`data`对类进行修饰，如：
```Kotlin
    data class DataClassDemo(val int1: Int = 1, val int2: Int, val string1: String){
        ...
    }
```
&emsp;若类中没有多余的内容，可以去除`{}`代码块。使用时:
```Kotlin
    var cons = DataClassSample(1, 10, "A")
    println("cons int1 is ${cons.int1}")
    cons.int1 = 2
    println("cons int1 is ${cons.int1}")
```
&emsp;输出：
```Kotlin
    cons int1 is 1
    cons int1 is 2
```
###  &emsp;(2)生成新的对象
&emsp;使用`copy`生成新的对象,如：
```Kotlin
    println("cons string1 is ${cons.string1}")
    var cons1 = cons.copy()
    println("cons copy1-string1 is ${cons1.string1}")
    var cons2 = cons.copy(string1 = "B")
    println("cons copy2-string1 is ${cons2.string1}")
```
	拷贝了第一个DataDemo对象然后只修改了 data1的属性而没有
修改这个对象的其它状态，生成新的对象
		c) 映射
			映射对象的每一个属性到一个变量中,即多声明
			如val (date1, date2) = dataDemo
3)强烈支持Lambdas，但是要等我之后研究了再说T.T
4)内部类
直接定义的内部类是不能访问外部类的成员的，but，我们可以使用inner对相关的内部类进行修饰即可
5)接口
使用interface进行修饰，强大的是，其中可以定义具体的方法的具体实现，这是和java比较大的区别
