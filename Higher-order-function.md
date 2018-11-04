## 偏应用函数
* 含义
> 偏应用函数是一种表达式，你不需要提供函数需要的所有参数。代之以仅提供部分，或不提供所需参数。比如，要创建不提供任何三个所需参数的调用sum的偏应用表达式，只要在“sum”之后放一个下划线即可。然后可以把得到的函数存入变量。

> 偏应用函数是指在调用函数时，有意缺少部分参数的函数。如下：
```scala
  def m2(x:Int,y:Int,z:Int):Int={
    x+y+z
  }
  //调用
  val a = m2 _;
  println(a(1,3,6))
```
> 名为a的变量指向一个函数值对象。这个函数值是由Scala编译器依照偏应用函数表达式m2 _，自动产生的类的一个实例。编译器产生的类有一个apply方法带三个参数。产生的类扩展了特质Function3，定义了三个参数的apply方法。之所以带三个参数是因为m2 _表达式缺少的参数数量为三。Scala编译器把表达式a(1,3,6)翻译成对函数值的apply方法的调用，传入三个参数1,3,6。因此a(1,3,6)是下列代码的短格式：
```scala
  val a = m2 _;
  println(a.apply(1,3,6))
```
> 这种一个下划线代表全部参数列表的表达式的另一种用途，就是把它当作转换def为函数值的方式。
> 也可以传入部分参数
```scala
  def m2(x:Int,y:Int,z:Int):Int={
    x+y+z
  }
  //调用
  val a = m2(1,_:Int,_:Int);
  println(a(3,6))
```
## 偏函数
* 定义：
> 偏函数是指仅定义了输入参数的子集的函数
> 在Scala中的偏函数是通过特质PartialFunction[-A, +B]来定义的，查看PatialFunction特质的API，可看到PatialFunction定义如下：
```scala
trait PartialFunction[-A, +B] extends (A) ⇒ B
```
