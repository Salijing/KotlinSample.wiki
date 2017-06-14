### 1. 变量
&emsp;a)普通变量声明

&emsp;使用关键字var/val 进行声明（通过val声明的为只读属性），如 ：
```Kotlin
    var variable1: String
    val variable2: Array<String>
```
&emsp;b)初始化
```Kotlin
    var variable1: String = ""
    val variable2: Array<String> = arrayOf<String>("a","b")
```
&emsp;也可以对变量类型进行推断，如
```Kotlin
    var variable1 = ""
    val variable2 = arrayOf<String>("a","b")
```
1)	函数的基本创建
a)使用fun关键字声明
如fun test123(test1:Int):Int{return 2}
如上使用:指定返回参数类型，如果不指定则返回Unit对象		
b)方法还可以直接返回一个表达式
如fun add(x: Int,y: Int) : Int = x + y

2)	扩展函数
扩展函数数是指在一个类上增加一种新的行为，甚至我们没有这个类代码的访问权限。
如 fun Activity.sayHey(msg:String){};可以使用Activity直接调用.
	4）inline
		使用inline修饰的方法，会在调用处置换成真实的代码。内联方式会增加生成的代码，需要合理的使用它（不要内联一个复杂功能的大函数），可以提高性能，尤其在循环中。对其中的方法参数使用uninline，即可不引入

c)静态变量
		类似于java的static变量，可以使用伴随变量，关键字为companion object
如 companion object{
var sName=“Chall”
}
注：语句结尾可以省略使用;结尾咯
