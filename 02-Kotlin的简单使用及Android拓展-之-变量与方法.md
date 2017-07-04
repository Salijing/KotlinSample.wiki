## 1.变量
### &emsp;(1)普通变量声明

&emsp;使用关键字var/val 进行声明（通过val声明的为只读属性），如 ：
```Kotlin
        var variable1: String
        val variable2: Array<String>
```
### &emsp;(2)初始化
```Kotlin
        var variable1: String = ""
        val variable2: Array<String> = arrayOf<String>("a","b")
```
&emsp;也可以对变量类型进行推断，如
```Kotlin
        var variable1 = ""
        val variable2 = arrayOf<String>("a","b")
```
### &emsp;(3)扩展

&emsp;可以为某个对象扩展属性。如：
```Kotlin
        package dev.chall.kotlindemo.important

        import important.ConstructDemo

        //不可变
        val ConstructDemo.extendTest1: String
            get() = this.aValue
        //可变
        internal var ConstructDemo.extendTest2: String
            get() = this.aValue
            set(value) {
                this.aValue = value
            }
```
&emsp;使用：
```Kotlin
        package chall.dev.kotlindemo

        import important.ConstructDemo
        import org.junit.Test

        /**
         * Example local unit test, which will execute on the development machine (host).

         * @see [Testing documentation](http://d.android.com/tools/testing)
         */
        class ExtendMethodDemo {
            @Test
            @Throws(Exception::class)
            fun addition_isCorrect() {
                var extend1 = ConstructDemo(1)
                println("before -> " + extend1.aValue)
                extend1.aValue = "doChange"
                println("after -> "+extend1.aValue)
            }
        }
```
&emsp;输出:
```text
        before -> just a value
        after -> doChange
```
&emsp;这样`ConstructDemo`对象及其子类皆可以调用`extendTest1`、`extendTest2`属性，同时申明也受到访问修饰符的限制，这点可以看下[《Kotlin的简单使用及Android拓展三：访问修饰符》](https://github.com/Salijing/KotlinSample/wiki/%E3%80%8AKotlin%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E5%8F%8AAndroid%E6%8B%93%E5%B1%95%E4%B8%89%EF%BC%9A%E8%AE%BF%E9%97%AE%E4%BF%AE%E9%A5%B0%E7%AC%A6%E3%80%8B)

### &emsp;注意
> * 扩展写在文件的顶层/最外层,这样才可以被全局（当然受访问限制符限制）访问
> * 扩展写在类中,只能在类中进行访问（当然子类是否可以继承等也是受访问限制符限制）
## 2.方法
### &emsp;(1)声明

&emsp;使用`fun`关键字,如
```Kotlin
        fun (value:String):Int{return 2}
```
&emsp;如上使用:指定返回参数类型，如果不指定则返回`Unit`对象,当然`Unit`也可以作为对象返回

&emsp;还可以直接返回一个表达式，如：
```Kotlin
        fun add(x: Int,y: Int) : Int = x + y
```
### &emsp;(2)入参

&emsp;方法（函数）的入参可以指定默认值，如
```Kotlin
        fun sayHello(who: String = "Chall" , msg: String = "Hello"){
            println("$who - said - $msg")
        }
        ...
        sayHello()
```
&emsp;输出
```Kotlin
        Chall - said - Hello
```
&emsp;传参时，入参的传递是从第一个开始的，如：
```Kotlin
        fun sayHello(who: String = "Chall" , msg: String){
            println(msg)
        }
        ...
        sayHello("Hello")
```
&emsp;这样就会报错了`Error:(74, 25) No value passed for parameter msg`：第二个参数没有传值。这点要注意下。如下：
```Kotlin
        fun sayHello(who: String, msg: String = "Hello") {
            println("$who - said - $msg")
        }
        ...
        sayHello("Chall")
```
&emsp;输出：
```text
        Chall - said - Hello
```
&emsp;这样是完全可以的。
***
&emsp;入参也支持可变，使用关键字`vararg`(可变参数一般放在最后一位，而且一个函数的入口只能有一个`vararg`哦~),如：
```Kotlin
        printlnList("a", "b", "c")
        ...
        fun  printlnList(vararg memList:String) {
            for (mem in memList) {
                println("mem is "+mem)
            } 
        }
```
&emsp;输出：
```text
        mem is a
        mem is b
        mem is c        
```

### &emsp;(3)扩展函数

&emsp;扩展函数数是指在一个类上增加一种新的行为，甚至我们没有这个类代码的访问权限。如 
```Kotlin
        package dev.chall.kotlindemo.important

        import important.ConstructDemo

        private fun ConstructDemo.sayHey(msg: String) {
            println("it say $msg")
        }
````
&emsp;这样`ConstructDemo`对象及其子类即直接调用.
### &emsp;注意事项等与变量扩展类似

### &emsp;(4）函数内联

&emsp;使用`inline`修饰的方法，会在调用处置换成真实的代码。内联方式会增加生成的代码，需要合理的使用它（不要内联一个复杂功能的大函数），可以提高性能，尤其在循环中。对其中的方法参数使用`noinline`（这里有点高阶函数的味道，类似就不说了），即可不引入。如：
```Kotlin
        fun addition_isCorrect() {
            println("sum resuslt is ${sum(1, 2)}")
            println("sum resuslt is ${sub(1, 2, ::subReal)}")
        }

        ...

        inline fun sum(a: Int, b: Int): Int {
            return a + b
        }

        inline fun sub(a: Int, b: Int, noinline doSub: (a1: Int, b1: Int) -> Int): Int {
            return doSub(a, b)
        }

        fun subReal(a: Int, b: Int): Int {
            return a - b
        }
```
&emsp;输出
```text
        sum resuslt is 3
        sum resuslt is -1
```
**补充：2017/6/28**

&emsp;关于方法参数，在第三方调用内联函数是，方法参数一般通过反射的方式获取并传递，这里注意下，作为反射传入的方法要处于所在文件的顶层，不然会报错的哟，[关于反射可以部分参考《08-Kotlin的简单使用及Android拓展-之-反射》](https://github.com/Salijing/KotlinSample/wiki/08-Kotlin%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E5%8F%8AAndroid%E6%8B%93%E5%B1%95-%E4%B9%8B-%E5%8F%8D%E5%B0%84)

### &emsp;(5)中缀表示法

&emsp;一个方法满足一下三个条件：
* &emsp;是成员函数或扩展函数
* &emsp;函数只有一个入参
* &emsp;`fun`使用`infix`关键字标注
&emsp;我们就可以写中缀表达式了，即：
```text
        调用对象 方法名 入参
```
示例：
```Kotlin
        fun addition_isCorrect() {
            this doPrint "hahah"
            println("int(1)-plus1(2) -> ${1 plus1 2}")
        }
        
        ...
        
        infix fun doPrint(msg: String) {
            println(msg)
        }

        infix fun Int.plus1(value: Int): Int {
            return this + value + 1
        }
```
输出：
```text
        hahah
        int(1)-plus1(2) -> 4
```
### &emsp;(6)函数上的泛型
```Kotlin
        fun <T> MethodName(item: T): List<T> {
            // ……
        }
```
&emsp;示例：
```Kotlin
        fun <T> sayBye(vararg msg: T): List<T> {
            return msg.asList()
        }

        ...

        println("sayBye result->${sayBye("a", "b", "c")}")
```
&emsp;输出：
```text
        sayBye result->[a, b, c]
```
### &emsp;(7)尾递归
&emsp;弱弱的说句，我可能极少用到哒，看下[什么是尾递归（尾调用）](https://zh.wikipedia.org/wiki/%E5%B0%BE%E8%B0%83%E7%94%A8)。

&emsp;使用关键字`tailrec`修饰方法，且方法格式为在函数代码行最后调用自身。其作用是啥咧？
### &emsp;优化递归
&emsp;示例：
```Kotlin
        testTailrec(-1)

        ...

        fun testTailrec(x: Int) {
            if (x > 30000) {
                println("testTailrec is end")
            } else {
                println("testTailrec to next++")
                testTailrec(x + 1)
            }
        }
```
&emsp;执行起来会发生啥？报异常：`java.lang.StackOverflowError`

&emsp;换一种：
```Kotlin
        testTailrec(-1)

        ...

        tailrec fun testTailrec(x: Int) {
            if (x > 30000) {
                println("testTailrec is end")
            } else {
                println("testTailrec to next++")
                testTailrec(x + 1)
            }
        }
```
&emsp;输出：
```text
        testTailrec to next++
        ...
        testTailrec to next++
        testTailrec is end
```
&emsp;完美了，优化的效果就出来了，以为没报错T.T

&emsp; **注意**，如下：
```Kotlin
        testTailrec(-1)

        ...

        tailrec fun testTailrec(x: Int) {
            if (x > 30000) {
                println("testTailrec is end")
            } else {
                println("testTailrec to next++")
                try {
                    testTailrec(x + 1)
                } catch (e: Exception) {
                    e.printStackTrace()
                }
            }
        }
```
&emsp;又报错啦！！！异常：`java.lang.StackOverflowError`，这里告诉我们使用时的**另一个规则**：

### &emsp;尾递归方法代码调用自身时，调用的代码必须是当前代码逻辑执行的最后一行的代码，且不能被try...catch...包裹！！

***

**插一句，有木有发现方法/函数的入参有啥注意的的地方吗？**

入参为`val`，不可修改，是不~~~~~~~~~~_......不可修改

***
## 3.静态
&emsp;类似于java的`static`变量，可以使用伴随变量，关键字为`companion object`(注意：是相当于变量加了`static`修饰，不是`static`和`final`)，如
```Kotlin
    class StaticDemo{

        companion object {

            final var finalStaticString = "static object"

            var staticString = "static object"
            var staticInt = 1

            fun doStatic(value: String = "value"): Unit {
                println("doStatic value is $value")
            }

            fun printlnStatic(msg: String) {
                println(msg)
            }
        }
    }
```
***

~~废话一句，Kotlin语句结尾可以省略`;`
