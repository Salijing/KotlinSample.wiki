## 1. `if`
### &emsp;(1)基本用法：
```Kotlin
    if(condition1){
        …
    }else if(condition2){
        …
    }else{
        …
    } 
```
### &emsp;(2)可用作返回表达式，返回流程结果，如：
```Kotlin
    val ifTest = if (x>0) x else 0
```
## 2. `when`
### &emsp;(1)基本用法：
```Kotlin
    when (比对对象){
        匹配对象 -> {...TODO...}
        匹配对象 -> {...TODO...}
        ...
        else -> {...TODO...}
    }
```
### &emsp;(2)示例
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
&emsp;输出
```text
    when-result : 2
```
## 3. `for`
&emsp;基本用法：
```Kotlin
    for (item in collection) {
        print(item)
    }
```
&emsp;用法和java几乎都是一样的，就不做细说了。关于`in`的用法，之后会说下。

## 4. `while`
&emsp;基本用法：
```Kotlin
    while(Condition){
        ...TODO...
    }
```
&emsp;还有`do-while`都和java几乎一毛一样，就不说了

## 5. 关于关键字`in`
&emsp;这里简单说下关于`in`的用法

### &emsp;(1)作为判断条件，如`if`、`while`等中使用：
```Kotlin
    var in1 = 1;
    if (in1 in 1..10)
        println("in1 is $in1")
```
&emsp;对其转换下就明白了(就是个全闭合区间)：
```Kotlin
    var in1 = 1;
    if (1 <= in1 && in1 <= 10)
        println("in1 is $in1")
```
&emsp;输出
```text
    in1 is 1
```
### &emsp;(2)作为循环条件，如在`for`中使用：
```Kotlin
    var in2 = "abcdefg"
    print("item is ")
    for (inItem in in2) {
        print("$inItem ;")
    }
```
&emsp;输出：
```text
    item is a ;b ;c ;d ;e ;f ;g ;
```
&emsp;这里的作用就是遍历。
```Kotlin
    for (used by loop): "for" "(" annotations (multipleVariableDeclarations | variableDeclarationEntry) "in" expression ")" controlStructureBody;
```
### &emsp;(3) `for`可以循环遍历任何提供了迭代器的对象。即：对象继承`Iterable<T>`，
```Kotlin
    /**
     * Classes that inherit from this interface can be represented as a sequence of elements that can
     * be iterated over.
     * @param T the type of element being iterated over. The iterator is covariant on its element type.
     */
    public interface Iterable<out T> {
        /**
         * Returns an iterator over the elements of this object.
         */
        public operator fun iterator(): Iterator<T>
    }
    
    ...
    
    /**
     * An iterator over a collection or another entity that can be represented as a sequence of elements.
     * Allows to sequentially access the elements.
     */
    public interface Iterator<out T> {
        /**
         * Returns the next element in the iteration.
         */
        public operator fun next(): T
    
        /**
         * Returns `true` if the iteration has more elements.
         */
        public operator fun hasNext(): Boolean
    }    
```
&emsp;如以下实现：
```Kotlin
    fun addition_isCorrect() {
        var customIterable = CustomIterable()
        for (value in customIterable) {
            println("current value is $value")
        }
        println("巡结束了")
    }

    class CustomIterable : Iterable<String> {
        operator override fun iterator(): Iterator<String> {
            return CustomIterator()
        }
    }

    class CustomIterator : Iterator<String> {
        var isOk = true
        /**
         * 最终返回决定是否执行next()
         */
        operator override fun hasNext(): Boolean {
            println("in hasNext()")
            if (isOk) {
                isOk = false;
                return true
            }
            return isOk
        }

        operator override fun next(): String {
            println("in next()")
            return "大王叫我来巡山~"
        }
    }
```
&emsp;输出：
```text
    in hasNext()
    in next()
    current value is 大王叫我来巡山~
    in hasNext()
    巡结束了
```