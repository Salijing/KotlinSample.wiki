# null安全是Kotlin中最令人感兴趣的特性之一
***
## 1.声明
&emsp;声明一个变量时，如果其可`null`,通过在类型后增加一个问号`?`，如:
```Kotlin
    val a: Int? = null
```
&emsp;如果写成这样：
```Kotlin
    val a: Int = null
```  
&emsp;初始化编译报错:`Null can not be a value of a non-null type Int`

## 2.使用
&emsp;在具体使用时，可以通过安全访问操作符`?`,这个问号的作用真是大啊！！如：
```Kotlin
    val b = a?.toString() ?: ""
```
这里
如 
这里介绍下操作符 ?. ?: ,作用如：
if（null != a）{
return a.toString();
}else{
return “”;
}
3）入口
	一般函数入口，如：
	fun test123(test:String?){
}
Test可为空
