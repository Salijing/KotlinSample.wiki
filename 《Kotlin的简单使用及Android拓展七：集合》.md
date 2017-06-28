粗略的讲，按读写属性分为只读集合和读写集合；按类别分为Map、List、Set等
## 1.Map
&emsp;Map可以使用Java的Map子类声明，也就可以使用`mapOf`等方法生成：
```Kotlin
    var map = HashMap<String, Int>()
    map["1"] = 1
    println("hasmap[1] is ${map["1"]}")
    map["2"] = 2
    println("hasmap[2] is ${map.get("2")}")
    println("hasmap[12] is ${map.get("12")}")
```
&emsp;输出：
```text
    hasmap[1] is 1
    hasmap[2] is 2
    hasmap[12] is null
```
&emsp;`HashMap`的用法就是相当于Java去除new。赋值时可以通过`map["1"]`(数组方法成员的方式)设置和读取数据。如果没有这个Key，返回空（null）

&emsp;也可以使用另一种方式：
```Kotlin
    var testMap = mapOf<String, Int>("a" to 1, Pair("key", 1))
    println("a is ${testMap.get("a")}")
```
&emsp;输出：
```text
    a is 1
```
&emsp;这里生成的`testMap`是只读的`LinkedHashMap`（只可取值不可添加新值）。初始化是使用`Key to value`的方式添加key-value，也可以使用`Pair`。这里说一下"Pair<K, V>":
```Source
    public data class Pair<out A, out B>(
        public val first: A,
        public val second: B
                                    ) : Serializable {

        /**
         * Returns string representation of the [Pair] including its [first] and [second] values.
         */
        public override fun toString(): String = "($first, $second)"
        }
```
&emsp;这个其实就是一个数据类，`first`代表键值，`second`代表值。可以使用其作为Map的键值对。

&emsp;`mapOf`返回的是只读的，如果要使用可添加的怎么办呢？Kotlin提供了`mutableMapOf`生成：
```Kotlin
    var testMutableMap = mutableMapOf<String, Int>("a" to 1, P
    println("a is ${testMutableMap["a"]}")
    testMutableMap.remove("a")
    println("a is ${testMutableMap["a"]}")
    testMutableMap["a"] = 121
    println("a is ${testMutableMap["a"]}")
```
&emsp;输出：
```text
    a is 1
    a is null
    a is 121
```
&emsp;Kotlin对Map提供了很多便捷的方法：remove、repalce、compute、merge等等，自己去尝试尝试吧！

&emsp;说个常用的吧，遍历Map：
```Kotlin
    for (entry in map) {
        println("for: key is ${entry.key}; value is ${entry.value}; is Map.Entry？ ${entry is Map.Entry<*, *>}")
    }
    
    map.forEach { t, u -> println("forEach: key is "+t + "; value is " + u) }
```
&emsp;输出：
```text
    for: key is 1; value is 1; is Map.Entry？ true
    for: key is B; value is 2; is Map.Entry？ true
    forEach: key is 1; value is 1
    forEach: key is B; value is 2
```
&emsp;注意哦，这里又使用到了`in`，得到的是`Map.Entry`；Kotlin还提供了便捷的`forEach`,完成遍历.

## 2.List
&emsp;用法和上面的类似，贴代码：
```Kotlin
    var writeList = ArrayList<String>()
    writeList.add("A")
    writeList.add("B")
    writeList.add("C")
    for (value in writeList) {
        println("for: writeList value is " + val
    }
    writeList.forEachIndexed { index, s ->
        println("forEachIndexed: writeList value
    }
    writeList = arrayListOf()
    writeList.add("Q")
    var writeLinkedList: LinkedList<String> =Lin
    writeLinkedList.add("LinkedL0")
    println("writeLinkedList[0] is "+writeLinked
    writeList = mutableListOf<String>() as Array
    writeList.add("W")
    var testList = listOf(1, 2, 3, 4, 5, -10)
    println("testList has = 5 -> ${testList.any { it == 5 }}")
```
&emsp;输出：
```text
    for: writeList value is A
    for: writeList value is B
    for: writeList value is C
    forEachIndexed: writeList value is A; index is 0
    forEachIndexed: writeList value is B; index is 1
    forEachIndexed: writeList value is C; index is 2
    writeLinkedList[0] is LinkedL0
    testList has = 5 -> true
```
&emsp;由上：
* `listOf`返回的是只读(只可读取)的`ArrayList`类型
* `mutableListOf`返回的是可读写的`ArrayList`类型
* 可以类似Java那样`LinkedList<String>()`生成相关列表对象（不需要`new`）
* `for-in`和`forEach`的方式用来遍历列表，`forEachIndexed`这个遍历返回还会加上当前访问列表元素的序号。
* Kotlin提供了许多有用的内置方法：判断（any、all等）、统计（count等）、取值（max、minBy等）、筛选（filter等）、集合操作（groupBy、plus等）等等众多功能，不一一讲了。

## 3.Set
&emsp;不想说了，和上面的使用很多类似，触类旁通去吧~~~~~~~~~
