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
&emsp;以上所说的又称之为**主构造函数**（或者叫做第一构造函数），所以还有**次构造函数**,使用关键字`constructor`：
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
###  &emsp;(2)对象的复制
&emsp;使用`copy`生成新的对象,如：
```Kotlin
    println("cons string1 is ${cons.string1}")
    var cons1 = cons.copy()
    println("cons1 copy1-string1 is ${cons1.string1}")
```
&emsp;输出：
```Kotlin
    cons string1 is A
    cons copy1-string1 is A
```
&emsp;这样就将`cons`的内容就拷贝到了新的对象`cons1`中了。我们也可以copy的同时对其修改某些属性：
```Kotlin
    println("cons string1 is ${cons.string1}")
    var cons2 = cons.copy(string1 = "B")
    println("cons2 copy2-string1 is ${cons2.string1}")
```
&emsp;输出：
```text
    cons string1 is A
    cons2 copy2-string1 is B
```
&emsp;这样复制的新的对象`cons2`的`string1`的属性就改变了。

###  &emsp;(3)映射
&emsp;映射对象的每一个属性到一个变量中,即多声明,如:
```Kotlin
    val (int1, int2, string1) = cons
    println("values is $int1 ,$int2 ,$string1")
```
&emsp;输出：
```text
    values is 2 ,10 ,A
```
&emsp;也可以输出部分数据（输出是从左到右）：
```Kotlin
    val (int1, int2: Int) = cons
```
&emsp;这样是Ok的，但是：
```Kotlin
    val (int1, string1: String) = cons
```
&emsp;报错：`'component2()' function returns 'Int', but 'String' is expected`，因为从左到右，是Int-Int-String，类型不一致了。

&emsp;那么这里说个牛掰的符号`_`,作为省略符，如：
```kotlin
    val (int1, _, string1: String) = cons
    println("values is $int1  ,$string1")
```
&emsp;输出：
```text
    values is 2  ,A
```
###  &emsp;(4)Kotlin内置
&emsp;Kotlin提供了数据类的同时也给了我们两个标准的数据类：``和``
```Kotlin
    var mPair = Pair<String, Int>("first", 101)
    println("mPair is ${mPair.first},${mPair.second}")
    var mTriple = Triple<String, Boolean, Double>("first", false, 2.0)
    println("mTriple is ${mTriple.first},${mTriple.second},${mTriple.third}")
```
&emsp;输出：
```text
    mPair is first,101
    mTriple is first,false,2.0
```
## 4.枚举类
###  &emsp;(1)声明
使用关键字`enum`修饰枚举类，对象以`,`分割，结尾以`;`结尾，如：
```Kotlin
    enum class Simple {
        EnumA, EnumB, EnumC;
    }

    enum class Simple1(index: Int) {
        EnumD(1), EnumE(2), EnumF(3);
    }
```
&emsp;`EnumA, EnumB, EnumC`即为枚举类`Simple`的对象，你没看错，就是对象，我看了好久才明白。这里相当于：
```Kotlin
   EnumA = Simple() 
   EnumB = Simple() 
   EnumC = Simple() 
   EnumD = Simple1(1) 
   EnumE = Simple1(2) 
   EnumF = Simple1(3) 
```
###  &emsp;(2)重载
&emsp;数据类可以重载其中的方法和变量的就和类的重载一样（`open`->`override`）
```Kotlin
    enum class Values() {
        //声明A\B\C三个对象哦
        A {
            //重写变量
            override var label = "isA"
        },
        B {
            //重写方法
            override fun testEnum() {
                println("欢欢喜喜过大年")
            }
        },
        C;

        open var label = "unknown"
        open fun testEnum() {
            println("无语")
        }
    }
    ...

    println("A-label is ${Values.A.label}")
    println("B-label is ${Values.B.label}")
    Values.B.label = "tellME"
    println("B-label changed-> ${Values.B.label}")
    Values.A.testEnum()
    Values.B.testEnum()
}
```
&emsp;输出：
```text
    A-label is isA
    B-label is unknown
    B-label changed-> tellME
    无语
    欢欢喜喜过大年
```
&emsp;`A,B,C`就是对象，该怎么用就怎么用。
###  &emsp;(3)内置方法
&emsp;枚举类提供有`valueOf`和`values`两个方法

&emsp;a)`values`

&emsp;用于获取枚举类对象名和序号的列表，如：
```Kotlin
    Values.values().forEach {
        println("name is "+it.name + ";ordinal is " + it.ordinal)
    }
```
&emsp;输出：
```text
    name is A;ordinal is 0
    name is B;ordinal is 1
    name is C;ordinal is 2
```
&emsp;b)`valueOf`

&emsp;通过枚举类**对象名称**获取枚举类对象，如：
```Kotlin
    println("Values-A-label is "+Values.valueOf("A").label)
```
&emsp;输出：
```text
    Values-A-label is isA
```
&emsp;如果枚举类对象名称不存在`Values.valueOf("FF")`,就会报错：`java.lang.IllegalArgumentException: No enum constant dev.chall.kotlindemo.important.Values.FF`
## 5.密封类
&emsp;使用关键字`sealed`修饰类（这个类让我是操碎了心啊，看了好久，久久不能平静，看不懂啊！)。先看个例子：
```Kotlin
    sealed class Original {
        open var flag = 1
        open fun A() {}
    }
```
&emsp;就和一般的类使用就好了。
### &emsp;注意以下几个点：
* &emsp;使用`sealed`修饰的类可以被继承（不需要使用`open`）
* &emsp;继承`sealed`类的子类必须要和它在同一个文件内（使用时不需要），子类的子类就不需要了
&emsp;示例：
```Kotlin
    //子类必须和Original类在同一个文件
    class First : Original() {
        override fun A() {}
    }

    class Second : Original() {
        override var flag: Int = 2
    }
```
&emsp;如果不在同一个文件：`This type is sealed, so it can be inherited by only its own nested classes or objects`

&emsp;之后看到了这样一句对该修饰符的描述："使用密封类的关键好处在于使用 when 表达式 的时候，如果能够验证语句覆盖了所有情况，就不需要为该语句再添加一个 else 子句了。"（我就呵呵了，哎，估计我以后很少用到这个类吧）。具体用法如下：
```Kotlin
    fun sealed(orig: Original) {
        when (orig) {
            is First -> println("is First")
            is Third -> println("is Third")
        }
    }

    ...

    sealed(First())
```
&emsp;输出：
```text
    is First
```
## 6. 泛型
&emsp;我现在看到的就是:类泛型和方法泛型。接下来说的其实也不是依据这个来说的，哈哈哈
### &emsp;(1)一般形式
&emsp;(a)类
```Kotlin
    Generic<Array<String>>().test(arrayOf("a", "b"))
    
    ...
    
    class Generic<T>() {
        fun test(s: T) {
            println(s.toString())
        }
    }
```
&emsp;输出：
```text
    show info [Ljava.lang.String;@4cdf35a9
```
&emsp;(b)方法
```Kotlin
    printlnInfo<String>("hahha")
    
    ...
    
    fun <T> printlnInfo(value: T) {
        println("value is $value")
    }
```
&emsp;输出：
```text
    value is hahha
```
### &emsp;(2)型变
&emsp;说白了就是冗余转换，分为声明和使用两种（类声明/方法使用）

&emsp;在说之前先介绍下两个关键字`in`、`out`
* &emsp;`in`：父类到子类；方法中只可作入参
* &emsp;`out`：子类到父类；方法中只可作出参

&emsp;(a)声明

&emsp;示例
```Kotlin
    abstract class AbstractOut<T> {
        //只可作为出参（当然可以不返回）
        abstract fun returnT(): T
    }

    abstract class AbstractIn<T> {
        //只可作为入参
        abstract fun inputT(value: T)
    }

    ...

    fun testInOut(testOut: AbstractOut<String>, testIn: AbstractIn<Any>) {
        var doOut: AbstractOut<Any> = testOut
        var doIn: AbstractIn<String> = testIn
    }
```
&emsp;报错：类型不匹配
```text
    Type mismatch: inferred type is GenericDemo.AbstractOut<String> but GenericDemo.AbstractOut<Any> was expected
    Type mismatch: inferred type is GenericDemo.AbstractIn<Any> but GenericDemo.AbstractIn<String> was expected
```
&emsp;但是我真的要这样使用，例如将String作为Any（父类）使用，为什么不行呢？为了安全。这样我们就有了规避这种安全的方法,**在类声明时使用`in`和`out`**：
```Kotlin
    abstract class AbstractOut<out T> {
    }

    abstract class AbstractIn<in T> {
    }
```
&emsp;(2)使用
```Kotlin
    var from = arrayOfNulls<Any>(5)
    var to = arrayOf("a", "b")
    copy(from, to)
    println("from: 0->${from[0]} ;1-> ${from[1]}")
    ...
   
    fun copy(from: Array<Any?>, to: Array<Any>) {
        for (i in 0 until Math.min(from.size, to.size)) {
            from[i] = to[i]
        }
    }  
```
&emsp; String->Any报错：`Type mismatch: inferred type is Array<String> but Array<Any> was expected`,我们使用`in/out`,如下：
```Kotlin
    fun copy(from: Array<Any?>, to: Array<out Any>) {
        ...
    }
```
&emsp; 输出：
```text
    from: 0->a ;1-> b
```
### &emsp;(3)Star-projections
&emsp;使用修饰符`*`,其实就是代表任意，如：
```Kotlin
    fun testInOutStar(testOut: AbstractOut<String>, testIn: AbstractIn<Any>) {
        var doOut: AbstractOut<*> = testOut
        var doIn: AbstractIn<*> = testIn
    }
```
&emsp;就像是如下一样：
```Kotlin
    fun testInOutStar(testOut: AbstractOut<String>, testIn: AbstractIn<Any>) {
        var doOut:AbstractOut<String> = testOut
        var doIn: AbstractOut<String> = testIn
    }
```
&emsp;跟显著的例子就像是java中使用`List`一样：
```Java
    ArrayList mList = new ArrayList<String>();
```
&emsp;不需要指定。这个例子举得不恰当，但是使用起来感觉很像。

### &emsp;(4)泛型约束
```Kotlin
    Generic<String>().test("12345671")//OK
    Generic<Array<String>>().test(arrayOf("a", "b"))//Not ok

    ...

    class Generic<T:String>() {
        fun test(s: T) {
            println("show info " + s.toString())
        }
    }
```
&emsp;`Generic`只接受`String`及其子类，所以报错：`Type argument is not within its bounds: should be subtype of 'String'`.

&emsp;当然方法也同样适用：
```Kotlin
    fun <T : String> printlnInfo(value: T) {
        println("value is $value")
    }
```

&emsp;当我们要有多个约束条件，咋个整？这里提供给了方式处理这种情形:使用关键字`where`,以`,`分割：
```Kotlin
    fun <T> printlnInfo2(value: T)
            where T : Cloneable, T : Comparable<*> {
        println("value is $value")
    }
    
    class GenericWhere<T>()
    where T : Cloneable, T : Comparable<*> {
        fun test(s: T) {
            println("show info " + s.toString())
        }
    }
```


### 总结下in/out
<pre>
                        父 类
         out             ↑↓          方法：T只可作为入参
 方法：T只可作为出参.      ↑↓         in
                        子 类
</pre>


## 7. 内部类
&emsp;这个就没啥好讲的了：类里面写个类，叫做”累不累“，哈哈哈。注意一点就好了：**直接定义的内部类是不能访问外部类的成员的，but，我们可以使用inner对相关的内部类进行修饰即可**
```Kotlin
    class InnerAndReflectDemo(context: Context?) : ViewGroup(context) {

        ...

        inner class testInnerClass() {

        }
    }
```
## 8. 接口
&emsp;接口的定义大体和java一致，都使用关键字`interface`进行修饰，如：
```Kotlin
    interface InterfaceDemo {
        fun execute()
    }
```
&emsp;强大的是，其中可以定义具体的方法的具体实现，这是和java（8之前）比较大的区别：
```Kotlin
    interface InterfaceDemo {
        fun execute()

        //可以拥有具体实现
        fun execute(type: Int) {
            print("")
        }
    }
```
&emsp;实际使用中你会发现，没有办法想java那样定义变量：
```Kotlim
    interface InterfaceDemo {
        var variable1 = 1
    }
```
&emsp;error:`Property initializers are not allowed in interfaces`,不允许在接口中初始化。
```Kotlin
interface InterfaceDemo {
    var variable1: Int
}
```
&emsp;这是什么鬼？这样就Ok了?这个变量怎么用，我要申明怎么办呢？
```Kotlin
    interface InterfaceDemo {

        companion object {
            var variable2 = 2
            val variable3 = "AAA"
        }

       var variable1: Int

        fun execute()

        //可以拥有具体实现
        fun execute(type: Int) {
        print("is InterfaceDemo-execute，variable1 is "+variable1)
        }
    }

    class ImplInterface(override var variable1: Int) : InterfaceDemo {

        override fun execute() {
            InterfaceDemo.variable2 = 3
            //InterfaceDemo.variable3 =""
        }
    }

    class ImplInterface1() : InterfaceDemo {
        override var variable1: Int=1

        override fun execute() {
        }
    }
```
&emsp;就上面的代码分析下：
* &emsp;继承的方法和类如果使用需要使用`override`修饰
* &emsp;接口中`variable1`，属于类变量且只做了声明。其作为子类的初始化参数被继承重载（入口初始化或继承初始化）
* &emsp;接口中声明并作初始化的类变量需要定义成伴随变量`companion object`，`var`修饰的可以重载，`val`则相当于`public static final`
* &emsp;一个类可以继承多个接口（下面会说下）
 
&emsp;看下多接口继承。

&emsp;java中继承如下：
```java
    interface A {
        void A();
    }

    interface V {
        void A();
    }

    class C implements A,V{

        @Override
        public void A() {
            
        }
    }
```
&emsp;那么在Kotlin中也是这样吗？
```Kotlin
    interface InterfaceDemo {
        var variable1: Int

        //可以拥有具体实现
        fun execute(type: Int) {
            println("is InterfaceDemo-execute，variable1 is "+variable1)
        }
    }

    interface InterfaceMore {
        var variable1: Int
        var variable2: Int

        //可以拥有具体实现
        fun execute(type: Int) {
            println("is InterfaceMore-execute ，variable1 is" + variable1 + "，variable2 is" + variable2)
        }
    }

    class MoreImpl(override var variable1: Int, override var variable2: Int) : InterfaceDemo, InterfaceMore {
        override fun execute(type: Int) {
        }
    }

    ...

     MoreImpl(1, -1)
```
&emsp;感觉就是合并，没有多大区别。如果需要父类的方法功能实现：
```Kotlin
    class MoreImpl(override var variable1: Int, override var variable2: Int) : InterfaceDemo, InterfaceMore {
        override fun execute(type: Int) {
            super<InterfaceDemo>.execute(type)
            super<InterfaceMore>.execute(type)
        }
    }

    ...

     MoreImpl(1, -1).execute(101)
```
&emsp;输出：
```text
    is InterfaceDemo-execute，variable1 is 1
    is InterfaceMore-execute ，variable1 is1，variable2 is-1
```
**明天接着更，呱呱呱~~**
## 9. 抽象类
&emsp;使用关键字`abstract`进行修饰，和java类似
```Kotlin
    /**
     * Created by chall on 2017/6/21.
    */
    abstract class AbstractDemo {
        abstract fun <T : String> abstractFun(values: String = "", name: T): Int

        fun normalFun() {

        }
    }
```
## 11. 对象表达式
对我来说，遇到这个概念好新奇呀。其实他就类似与java的匿名内部类的使用。
### &emsp;(1)关键字
&emsp;使用关键字`object`修饰，可继承抽象类或实现接口，也可以啥也不做，就像自定义个类实现对象

### &emsp;(2)使用
&emsp;a)简单使用
```Kotlin
    fun testObject() {
        var onlyObjectIn= object {
            var valueString = "text"
            var valueInt = -1

            fun onlyPrintln(): Unit {
                println("打给你看看~")
            }
        }

        println("valueString is ${onlyObjectIn.valueString}, valueInt is ${onlyObjectIn.valueInt}")
        onlyObjectIn.onlyPrintln()
    }
```
&emsp;输出：
```text
    valueString is text, valueInt is -1
    打给你看看~
```
&emsp;这里就是生成了一个匿名类的对象并调用，是吧。
***
&emsp;衍生一下：
```Kotlin
    class ObjectDemo {
        var onlyObjectOut = object {
            var valueInt = -1
        }

        @Test
        fun testObject() {
            println("onlyObjectOut.valueInt is "+onlyObjectOut.valueInt)
        }
    }
```
&emsp;直接就报错了：`Unresolved reference: valueInt`，这是为毛?**Kotlin中所有的类都是派生自`Any`。当`object`不作为局部变量/私有全局变量/私有方法返回时：当`object`未指定超类，在引用时返回的对象是`Any`；当`object`拥有超类，在引用时返回的对象是超类(多个就是超类合体)对象，其自身的属性和方法也是无法引用的**
&emsp;a)局部变量

&emsp;作为局部变量使用上面已经说过，不再说了

&emsp;b)全局变量
```Kotlin
    class ObjectDemo {

        var onlyObjectOutPublic = object : InterfaceObject {
            var valueInt = -1
        }

        internal var onlyObjectOutInternal = object : InterfaceObject {
            var valueInt = -1
        }

        protected var onlyObjectOutProtected= object : InterfaceObject {
            var valueInt = -1
        }

        private var onlyObjectOutPrivate = object : InterfaceObject {
            var valueInt = -1
        }

        @Test
        fun testObject() {
            onlyObjectOutPrivate.valueInt//OK
            onlyObjectOutProtected.valueInt//error:Unresolved reference: valueInt
            onlyObjectOutInternal.valueInt//error:Unresolved reference: valueInt
            onlyObjectOutPublic.valueInt//error:Unresolved reference: valueInt
        }
    }
```
&emsp;由上**只有私有全局变量才可以**

&emsp;c)方法返回
```Kotlin
    class ObjectDemo {

        fun getObjectPublic() = object : InterfaceObject {
            var valueInt = -1
        }

        internal fun getObjectInternal() = object : InterfaceObject {
            var valueInt = -1
        }

        protected fun getObjectProtected() = object : InterfaceObject {
            var valueInt = -1
        }

        private fun getObjectPrivate() = object : InterfaceObject {
            var valueInt = -1
        }

        @Test
        fun testObject() {
            getObjectPrivate().valueInt//OK
            getObjectProtected().valueInt//error:Unresolved reference: valueInt
            getObjectInternal().valueInt//error:Unresolved reference: valueInt
            getObjectPublic().valueInt//error:Unresolved reference: valueInt
        }
    }
```
&emsp;由上**只有私有方法返回才可以**
### &emsp;(3)对象类
&emsp;所谓的对象类就是**单例**，**使用关键字`object`修饰的变量名称（觉得叫类更为确切）-定义对象类。可以通过对象类直接调用其中非`private`修饰的变量或方法（注意`object`中不支持`protected`）。其不可在函数内和匿名内部类中定义。**
```Kotlin
    class ObjectDemo {
    
        @Test
        fun testObject() {
            //局部变量
            var onlyObjectIn = object {
                  //匿名内部类内不可声明对象变量
    //            object TestObjectInObject {
    //                fun doPrintln() {
    //                    println("===testObjectVarInTopClass===")
    //                }
    //            }
            }
    
            //方法/函数内不可声明对象变量
    //        object TestObjectVarInMethod {
    //
    //        }
            TestObjectVarInTopFile.doPrintln();
            InterfaceObject.TestObjectInInterfaceInClass.doPrintln();
            AbstractObject.TestObjectInAbstractInClass.doPrintln();
            TestObjectVarInTopFile.doPrintln();
        }
        
        //类成员可以定义对象类
        object TestObjectVarInTopClass {
            fun doPrintln() {
                println("===testObjectVarInTopClass===")
            }
        }
    
    
        interface InterfaceObject {
            //接口中可以定义对象类
            object TestObjectInInterfaceInClass {
                fun doPrintln() {
                    println("===testObjectInInterfaceInClass===")
                }
            }
        }
    
        abstract class AbstractObject {
            //抽象类中可以定义对象类
            object TestObjectInAbstractInClass {
                fun doPrintln() {
                    println("===testObjectInAbstractInClass===")
                }
            }
        }
    }
    //文件顶层可以定义对象类
    object TestObjectVarInTopFile {
        fun doPrintln() {
            println("===testObjectVarInTopFile===")
        }
    
    }
```
&emsp;输出：
```text
    ===testObjectVarInTopFile===
    ===testObjectInInterfaceInClass===
    ===testObjectInAbstractInClass===
    ===testObjectVarInTopFile===
```
### &emsp;(3)特殊用法
&emsp;记不记得之前说的`companion object`，其在类中修饰可作为`static`使用，当然，其内的方法和变量也可被其子类继承（访问修饰符允许的前提下），这里就不再说了。

**2017/6/26 补充**：伴随变量是不会被继承重写的，它们的使用方式:**类名.变量名/方法名**

**这篇写的有点长，有点累，缓缓我继续写委托**

## 12. 委托
&emsp;所谓委托：
* &emsp;是啥么？我麻烦你帮我去做一件事。
* &emsp;有啥用？没啥用，都是把事情完成。
* &emsp;为啥存在？主要目的是解耦。
### &emsp;(1)类委托
&emsp;就是一个类的事情可以通过另外一个类去做

&emsp;使用规则：子类继承父类（**接口`interface`**），使用关键字`by`委托实现父类的对象干活（干的是父类接口中有的话噻）:

&emsp;**`[open] [abstract] class [<T>] 类名 (参数列表) : 接口父类 by 接口父类对象，接口父类 by 接口父类对象...`**

&emsp;a)简单的小例子

&emsp;见示例：
```Kotlin
    var normal = NormalDelegateImpl(ToDelegateImpl())
    normal.printSomething()
    normal.sayHello()
    normal.doPrintln("大王叫我来巡山！")

    ...

    interface DelegateInterface {
        fun printSomething()
        fun sayHello()
    }

    class ToDelegateImpl : DelegateInterface {
        override fun printSomething() {
            println("printSomething：我是被委托做输出操作的！")
        }

        override fun sayHello() {
            println("ToDelegateImpl-sayHello：我是被委托做输出操作的！")
        }
    }

    class NormalDelegateImpl(toImpl: ToDelegateImpl) : DelegateInterface by toImpl{

        override fun sayHello() {
            println("sayHello：我没有使用委托！")
        }
    }
```
&emsp;输出：
```text
    printSomething：我是被委托做输出操作的！
    sayHello：我没有使用委托！
```
&emsp;简单的解释下：`DelegateInterface`接口有两个子类：`ToDelegateImpl`和`NormalDelegateImpl`,`NormalDelegateImpl`可以复用`ToDelegateImpl`中的`printSomething`,但是通过`by toImpl`实际相当于将`NormalDelegateImpl`中实现接口的方法指定成`ToDelegateImpl`对象（`DelegateInterface `对象）的方法（即委托）。那么，我们只想委托`printSomething`，所以要自定义`sayHello`方法。

&emsp;还有个记忆的方法：为什么只能指定接口去处理委托，其他的不行吗？看这里`: DelegateInterface by toImpl`,如果`DelegateInterface`非接口,写法就是`: DelegateInterface() by toImpl`,直接报错了。（这里只是方便记忆类委托只能通过接口，没别的意思。通过接口有个好处，对类的委托功能容易理解和管理）。

&emsp;b)委托类及对象

&emsp;通过上面说的我们知道，需要通过关键字`by`指定委托类对象（接口父类或继承其的对象）。其中，继承类除了可以是上面的实现类，也可以是抽象类，如：
```Kotiln
    var abs = object : NormalDelegateImplAbstact(ToDelegateImpl()) {
        override fun smile() {
        }
    }
    abs.printSomething();
    abs.sayHello()

    ...

    open abstract class NormalDelegateImplAbstact(toImpl: ToDelegateImpl) : DelegateInterface by toImpl {

        override fun sayHello() {
            println("sayHello：我没有使用委托！")
        }

        abstract fun smile()
    }
```
&emsp;输出：
```text
    printSomething：我是被委托做输出操作的！
    sayHello：我没有使用委托！
```
&emsp;当然也可以使用继承类/抽象类的子类：
```Kotlin
    var extendAbs = ExtendAbs()
    extendAbs.printSomething();
    extendAbs.sayHello()
    extendAbs.smile()

    ...

    class ExtendAbs() : NormalDelegateImplAbstact(ToDelegateImpl()) {
        override fun smile() {
            println("see -> smile")
        }
    }
```
&emsp;输出：
```text
    printSomething：我是被委托做输出操作的！
    sayHello：我没有使用委托！
    see -> smile
```
&emsp;对象可以在类声明处带入，亦可以主动生成，只要能指定对象`by`就行。

&emsp;c)多个委托

&emsp;具体使用过程中，我们可能需要多个委托（很像java中的多个接口的实现）。如:
```Kotlin
    var normal = NormalDelegateImpl(ToDelegateImpl())
    normal.printSomething()
    normal.sayHello()
    normal.doPrintln("大王叫我来巡山！")

    ...

    interface DelegateInterface {
        fun printSomething()
        fun sayHello()
    }

    interface DelegateInterfaceSecond {
        fun sayHello()
        fun doPrintln(msg: String)
    }

    class ToDelegateImpl : DelegateInterface {
        override fun printSomething() {
            println("printSomething：我是被委托做输出操作的！")
        }

        override fun sayHello() {
            println("ToDelegateImpl-sayHello：我是被委托做输出操作的！")
        }
    }

    class ToDelegateSecondImpl : DelegateInterfaceSecond {
        override fun sayHello() {
            TODO("not implemented") //To change body of created functions use File | Settings | File Templates.
        }

        override fun doPrintln(msg: String) {
            println("doPrintln(被委托)：$msg")
        }
    }

    class NormalDelegateImpl(toImpl: ToDelegateImpl) : DelegateInterface by toImpl, DelegateInterfaceSecond by ToDelegateSecondImpl() {
    }
```
&emsp;觉得Ok不Ok？-------------------------------不OK。按照之前的写法，按理是没有问题的啊。Error：`Class 'NormalDelegateImpl' must override public open fun sayHello(): Unit defined in dev.chall.kotlindemo.important.DelegateClassDemo.NormalDelegateImpl because it inherits many implementations of it`。因为委托类`NormalDelegateImpl`委托`sayHello`(父类接口方法)给被委托对象,但是被委托对象`DelegateInterface`和`DelegateInterfaceSecond`都拥有`sayHello`，这样就会产生冲突。如何解决？（回家咯，明天再说，哈哈哈~~）

&emsp;书接上文

&emsp;解决的方式就是重载
```Kotlin
    class NormalDelegateImpl(toImpl: ToDelegateImpl) : DelegateInterface by toImpl, DelegateInterfaceSecond by ToDelegateSecondImpl() {

        override fun sayHello() {
            println("sayHello：我没有使用委托！")
        }
    
```
&emsp;将冲突的`sayHello`在委托者中重载。but，我真的是想委托其中之一TODO，怎么办？:
```Kotlin
    override fun sayHello() {
        toImpl.sayHello()
        println("sayHello：我没有使用委托！")
    }
```
&emsp;在委托者重写的的`sayHello`中通过被委托者的对象，调用相关的方法。是不是很简单~~~~~~~~~~~~~~~~~~~~
### &emsp;(2)委托属性
&emsp;一般格式：`val/var 属性名称: 属性类型 by 委托对象`（委托对象可以零时生成，变量引用也可以通过表达式/函数返回）

&emsp;委托属性一般体现在对属性的处理上，比如赋值，判空，值改变监听等等，可以看作是**委托他人处理的属性**。
* 自定义委托
* 延迟委托
* 监听委托
* 映射委托

&emsp;**(12.2.1)自定义委托**

&emsp;属性的控制一般通过`set`和`get`，自定义委托方法`setValue`和`getValue`来都到值得委托监管。这两个方法需要使用关键字`operator`进行修饰，类似于重定义的意思。（val属性对应`setValue`，var对应`setValue`+`getValue`；这些方法都是存在于被委托的类对象中）
```template
    class Delegate {
        //var
        operator fun getValue(thisRef: R, property: KProperty<*>): T
            //TODO 
            //Return T
        }
 
        operator fun setValue(thisRef: R, property: KProperty<*>, value: T){
            //TODO
        }
    }
```
&emsp;第一个参数`thisRef`指委托对象；第二个参数`property`指委托对象的自身属性属性（比如答应对象时显示的名称property.name）；`setValue`第三个参数`value`指设置的值。注意**T**是委托者的类型，即`getValue`返回值`T`类型,也即`var`委托者对象的被委托者的`setValue`的设置值的类型`T`。委托者最终的值是由`getValue`决定的。

&emsp;**(12.2.1.1)基本模板**
```Kotlin
    @Test
    fun testNormalDelegate(){
        var delegateSelf by DelegateSelf()
        delegateSelf = 9999
        println("delegateSelf-1 is " + delegateSelf)
        delegateSelf = 10001
        println("delegateSelf-2 is " + delegateSelf)
    }

    class DelegateSelf {
        operator fun getValue(thisRef: IntMe?, property: KProperty<*>): Int {
            println("getValue>> thisRef is $thisRef ;name is ${property.name}")
            return 10000
        }

        operator fun setValue(thisRef: IntMe?, property: KProperty<*>, value: Int) {

            println("setValue>> thisRef is $thisRef; value is $value; name is ${property.name}")
        }
    }

    class IntMe() {}
```
&emsp;输出：
```Kotlin
    setValue>> thisRef is null; value is 9999; name is delegateSelf
    getValue>> thisRef is null ;name is delegateSelf
    delegateSelf-1 is 10000
    setValue>> thisRef is null; value is 10001; name is delegateSelf
    getValue>> thisRef is null ;name is delegateSelf
    delegateSelf-2 is 10000
```
&emsp;我们从上得到:
* `delegateSelf `为可读写的不可为空的Int类型对象；
* 委托者`delegateSelf `通过被委托对象`DelegateSelf()`的`setValue`传递值`value`;
* 委托者`delegateSelf `通过被委托对象`DelegateSelf()`的`getValue`获取值
* thisRef始终为空，不知为啥？之后知道了来补充下。

&emsp;**(12.2.1.2)ReadOnlyProperty**
&emsp;顾名思义，只读的Delegate（可以看作提供了一个模板）
```Kotlin
    public interface ReadOnlyProperty<in R, out T> {
        public operator fun getValue(thisRef: R, property: KProperty<*>): T
    }
```
&emsp;示例
```Kotlin
    val testReadOnlyProperty: String by ReadOnlyDelegate("给TestOnlyReadProperty复制")
    println("testReadOnlyProperty is ${testReadOnlyProperty}")

    ...

    class ReadOnlyDelegate : ReadOnlyProperty<Any?, String> {

        val mValue: String

        constructor(value: String) {
            mValue = value
        }

        override fun getValue(thisRef: Any?, property: KProperty<*>): String {
            return mValue
        }
    }
```
&emsp;**(12.2.1.3)ReadWriteProperty**

&emsp;顾名思义，可读写的Delegate
```Kotlin
    public interface ReadWriteProperty<in R, T> {
    
        public operator fun getValue(thisRef: R, property: KProperty<*>): T

        public operator fun setValue(thisRef: R, property: KProperty<*>, value: T)
    }
```
&emsp;用法还上面类似，不再赘述


&emsp;**(12.2.1.4)provideDelagate**

&emsp;在预备作为被委托的对象类中定义操作符`provideDelegate`(或其扩展函数)，就可以通过`by`指定该被委托对象类的对象了，如：
```Kotlin
    @Test
    fun TestProvideDelegate() {
        var delegateValue by ProvideDelegate()
        delegateValue = 9999
        println("delegateValue-1 is " + delegateValue)
        delegateValue = 10001
        println("delegateValue-2 is " + delegateValue)
    }

    class ProvideDelegate {
        operator fun provideDelegate(thisRef: Any?, prop: KProperty<*>)
                : DelegateSelf {
            return DelegateSelf()
        }
    }

    class DelegateSelf {
        operator fun getValue(thisRef: IntMe?, property: KProperty<*>): Int {
            println("getValue>> thisRef is $thisRef ;name is ${property.name}")
            return 10000
        }

        operator fun setValue(thisRef: IntMe?, property: KProperty<*>, value: Int) {
            println("setValue>> thisRef is $thisRef; value is $value; name is ${property.name}")
        }
    }
```
&emsp;输出：
```Kotlin
    setValue>> thisRef is null; value is 9999; name is delegateValue
    getValue>> thisRef is null ;name is delegateValue
    delegateValue-1 is 10000
    setValue>> thisRef is null; value is 10001; name is delegateValue
    getValue>> thisRef is null ;name is delegateValue
    delegateValue-2 is 10000
```
&emsp;由上可以看出基本模板:`operator fun provideDelegate(thisRef: R, prop: KProperty<*>) : T{ return T的对象}`，其中T为可被委托的类（`setValue`,`getValue`）...其实这里看着复杂，说白了就是通过定义`provideDelegate`是该类类似实现`getValue`和`setValue`，就酱~~！

&emsp;**(12.2.2)内置委托**

&emsp;Kotlin内置了三个属性委托：延迟委托、监听委托、映射委托

&emsp;**(12.2.2.1)延迟委托**

&emsp;使用关键字[lazy](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/lazy.html),作用为**延迟对变量进行初始化（只做声明，当第一次使用时进行初始化）**
```Kotlin
    val testLazy: String by lazy() {
        println("this is TestLazy")
        Thread.sleep(500)
        "haha"
    }
    println("testLazy1 is $testLazy")
    println("testLazy2 is $testLazy")
```
&emsp;输出：
```text
    this is TestLazy
    testLazy1 is haha
    testLazy2 is haha
```
&emsp;由上，除了知道`testLazy`在第一次调用被初始化外，我们看到了**lazy对委托者初始化返回值为其代码块最后一行内容**

&emsp;`lazy`对委托属性初始化求值是有同步安全锁的：该值只在一个线程中计算，并且所有线程会看到相同的值;如果初始化可以多个线程同时执行，可以指定类型`lazy(LazyThreadSafetyMode.PUBLICATION)`;如果有且仅有一个线程使用该属性（初始化），那么你可以指定类型`lazy(LazyThreadSafetyMode.NONE)`模式,这样不会引起任何线程安全的问题和相关额外的开销。
```Kotlin
    val testLazy: String by lazy(LazyThreadSafetyMode.PUBLICATION) {
        println("this is TestLazy")
        Thread.sleep(500)
        "haha"
    }
    doAsync {
        //休息会，让别人调完我在调，就不用初始化了，因为已经初始化过了，哈哈哈
        Thread.sleep(1000)
        println("testLazy1 is $testLazy")
    }
    doAsync {
        println("testLazy2 is $testLazy")
    }
    doAsync {
        println("testLazy3 is $testLazy")
    }
```
&emsp;输出：
```text
    this is TestLazy
    this is TestLazy
    testLazy3 is haha
    testLazy2 is haha
    testLazy1 is haha
```
&emsp;指定三个线程调用，其中两个及时调用，导致`testLazy`初始化两次。
### &emsp;另外请注意，`lazy`一个线程只能初始化一次，所以它是不可修改的->只能使用`val`修饰

&emsp;**(12.2.2.2)监听委托**

&emsp;**当委托者变化（属性、值等）时，进行监听**，我们通过` var/val 委托者名称 [: 委托者类型] by Delegates.observable(初始化值){prop， old， new -> {TODO}}`，如：
```Kotlin
    var name: String by Delegates.observable("初始化") {
        prop, old, new ->
        println("old is  $old -> new is $new")
    }
    println(name)
    name = "赋值"
    println(name)
```
&emsp;输出：
```text
    初始化
    old is  初始化 -> new is 赋值
    赋值
```
&emsp;由上，当委托者发生变化（属性、值等：`prop`为变化后的最新属性，`old`为变化前的旧值,`new`为变化后的新值）后，通知我们可以做些操作，例如提示等等。但是无法拦截变化的操作，如果我们需要拦截怎么办？使用`Delegates.vetoable`代替`Delegates.observable`:
```template
    var/val 委托者名称 [: 委托者类型] by Delegates.vetoable(初始化值){
        prop， old， new -> 
            
            ...

            true/false//true：允许变化；false：不允许变化，保持原值
    }
```
&emsp;看示例：
```Kotlin
    var nameVetoable: String by Delegates.vetoable("初始化") {
        prop, old, new ->
        println("new is $new ;old is $old")
        true
    }
    println("nameVetoable is ${nameVetoable}")
    nameVetoable = "赋值"
    println("nameVetoable2 is ${nameVetoable}")
```
&emsp;输出：
```text
    nameVetoable is 初始化
    new is 赋值 ;old is 初始化
    nameVetoable2 is 赋值
```

```Kotlin
    var nameVetoable: String by Delegates.vetoable("初始化") {
        prop, old, new ->
        println("new is $new ;old is $old")
        false
    }
    println("nameVetoable is ${nameVetoable}")
    nameVetoable = "赋值"
    println("nameVetoable2 is ${nameVetoable}")
```
&emsp;输出：
```text
    nameVetoable is 初始化
    new is 赋值 ;old is 初始化
    nameVetoable2 is 初始化
```

&emsp;**(12.2.2.3)映射委托**

&emsp;常用于将委托者中的变量委托给Map进行管理
```Kotlin
    var useMap = UseMap(mapOf("a" to "is-a", "b" to 2))
    println("useMap: a is ${useMap.a}; b is ${useMap.b}")
    var useMutableMap = UseMutableMap(mutableMapOf("a" to "is-a", "b" to 2))
    println("useMutableMap: a is ${useMutableMap.a}; b is ${useMutableMap.b}")

    ...

    private class UseMap(map: Map<String, Any?>) {
        val a: String by map
        val b: Int by map
    }

    private class UseMutableMap(map: MutableMap<String, Any?>) {
        var a: String by map
        var b: Int by map
    }    
```
&emsp;输出：
```text
    useMap: a is is-a; b is 2
    useMutableMap: a is is-a; b is 2
```
&emsp;向委托者`UseMap`中传入`map`对象，其中的变量通过`by Map对象`实现Map映射委托。这里注意下，Map委托对象的变量为val，MutableMap对应的为var：因为Map是只读的，没有setValue的实现，MutableMap是读写的（关于集合，下一次小节会详细说下的）。

&emsp;**(12.2.2.4)空处理委托**

&emsp;使用模板：`var 变量名 [: T] by Delegates.notNull<T>()`,作用为当使用委托者时，如果为空，产生异常。
```Kotlin
    var testNotNull by Delegates.notNull<String>()
    println("testNotNull is $testNotNull")
```
&emsp;抛出异常：`java.lang.IllegalStateException: Property testNotNull should be initialized before get`,修改下：
```Kotlin
    var testNotNull by Delegates.notNull<String>()
    testNotNull = "init"
    println("testNotNull is $testNotNull")        
```
&emsp;输出：
```text
    testNotNull is init
```

**到此,这一篇终于写完了T______________________________________________T**
