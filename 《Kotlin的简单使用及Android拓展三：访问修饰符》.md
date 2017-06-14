## 默认使用`public`修饰符
### 1. 变量/方法：
* `public`：默认修饰符，被其修饰的在任何位置都能访问
* `internal`：在同一模块内使用(类似于AS中Project的一个Module)
* `private`：只能在当前源文件内使用,不可被继承等
* `protected`：类似private，另外可继承，即在子类中可见。
### 2. 类/接口：
* `public`：默认修饰符，被其修饰的在任何位置都能访问
* `internal`：在同一模块内使用
* `private`：表示只在这个类(以及它的所有成员)之内可以访问
* `protected`：不能使用在文件顶层，其他类似private，而且可继承，即在子类中可见。

***

特别对类/接口的`protected`说明下,见示例：
```Kotlin
    package dev.chall.kotlindemo.important

    /**
     * Created by chall on 2017/6/14.
     */
    protected class classOnTopLevel(){

  }
```
此时`classOnTopLevel`处于最外层或者说是顶层，就直接报错了：
```text
    Error:(6, 1) Modifier 'protected' is not applicable inside 'file'
```
但是，然而，不写在顶层就可以了吗？
```Kotlin
    package dev.chall.kotlindemo.important

    /**
     * Created by chall on 2017/6/14.
     */
    class ProtectedOnClass {
        protected class classNotTopLevel{
            
        }
    }
```
是的，就可以了