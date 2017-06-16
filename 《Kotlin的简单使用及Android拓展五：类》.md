1)初始化参数
		a) 类名后添加参数
			如class ConstructDemo(name: String, name2: String){}
		b) 为类添加初始化方法
			如 class ConstructDemo(){
				constructor(name:String, name2: String){
		…
}
}
c)类初始化方法
init为类的初始化入口
如 class ConstructDemo(){
				init{
		…
}
这里注意下，类先是执行init然后执行constructor
2)数据类
a)使用关键字data对类进行修饰
如：data class DataDemo(val data1:String,val data2:Int)
var dataDemo = dataDemo(“data1”,1)
println(dataDame.data1) 
println(dataDame.data2)
		b)可以使用copy生成新的对象
如var dataDemo = dataDemo(“data1”,1)
var dataDemo2 = dataDemo.copy(data1 = “data1Copy”)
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
