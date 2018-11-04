## 方法与函数(Method function)
### 概述：
> Scala 有方法与函数，二者在语义上的区别很小。Scala 方法是类的一部分，而函数是一个对象可以赋值给一个变量。换句话来说在类中定义的函数即是方法。

>Scala 中的方法跟 Java 的类似，方法是组成类的一部分。

>Scala 中的函数则是一个完整的对象，Scala 中的函数其实就是继承了 Trait 的类的对象。

>Scala 中使用 val 语句可以定义函数，def 语句定义方法。
```scala
class FunctionAndMethod {
  def m(x: Int) = x + 3
  val f = (x: Int) => x + 3
}
```
### 方法(method)
1. 声明
```scala
   def functionName ([参数列表]) : [return type]
```
**注意**：*如果不写等于号和方法主体，那么方法会被隐式声明为抽象(abstract)，包含它的类型于是也是一个抽象类型*。
2. 定义
> 方法定义由一个 def 关键字开始，紧接着是可选的参数列表，一个冒号 : 和方法的返回类型，一个等于号 = ，最后是方法的主体。Scala 方法定义格式如下：
```scala
   def functionName ([参数列表]) : [return type] = {
     function body
     return [expr]
  }
```
> 以上代码中 return type 可以是任意合法的 Scala 数据类型。参数列表中的参数可以使用逗号分隔。以下方法的功能是将两个传入的参数相加并求和：
```scala
  object add{
   def addInt( a:Int, b:Int ) : Int = {
      var sum:Int = 0
      sum = a + b
      return sum
   }
 }
```
> 如果方法没有返回值，可以返回为 Unit，这个类似于 Java 的 void, 实例如下：
```scala
object Hello{
   def printMe( ) : Unit = {
      println("Hello, Scala!")
   }
}
```
> 可以指定参数的默认值
```scala
  object add{
   def addInt( a:Int, b:Int=1 ) : Int = {
      var sum:Int = 0
      sum = a + b
      return sum
   }
 }
```
> 可变参数
```scala
def option(args:Int*): Unit = {
    println(args(3))
    for(arg <- args){
      println(arg);
    }
  }
```
> 内置方法
```scala
def factorial(i: Int): Int = {
    def fact(i: Int, accumulator: Int): Int = {
      if (i <= 1)
        accumulator
      else
        fact(i - 1, i * accumulator)
    }
    fact(i, 1)
  }
```
> 指定参数名称
```scala
object Test {
   def main(args: Array[String]) {
        printInt(b=5, a=7);//Value of a :  7   Value of b :  5
   }
   def printInt( a:Int, b:Int ) = {
      println("Value of a : " + a );
      println("Value of b : " + b );
   }
}
```
### 函数(fuanction)
1. 定义
* 不指定函数返回值类型
```scala
 val f1 = (参数列表)=>{
   函数主体
 }
```
* 指定函数返回值类型
```scala
 val func :入参类型=>返回值类型= {
   函数主体
 }
```
* 匿名函数
```scala
(参数列表)=> {
  函数主体
}
```
### 函数与方法的区别
*函数本身可以当成一参数传递,而方法不能，只能把方法本身的返回值传进去*
```scala
 val f1=(a:Range)=>{
   a.map(_*10)
 }
 def m1(f:Range=>IndexedSeq[Int])={
   f(1 to 10)
 }
```
