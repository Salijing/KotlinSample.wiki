1．	空的处理
null安全是Kotlin中最令人感兴趣的特性之一
1)	初始化
指定一个变量是可null是通过在类型的最后增加一个问号
如val a: Int? = null  否则初始化编译器报错
2）使用
	使用安全访问操作符”?”
如 val b = a?.toString() ?: ""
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
