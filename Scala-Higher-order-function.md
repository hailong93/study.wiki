## 高阶函数
* 定义
> 将其他函数作为参数，或者其结果是函数的函数
```scala
    def apply(f:Int=>String,v:Int)={
      f(v)
    }
    def layout(x:Int)={
      x.toString
    }
    println(apply(layout,10))

    //打印结果   10
```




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

> 可以看出以下特点：

> * 是一个将类型A转为类型B的特质。
> * 接受A类型的输入参数，返回值为B类型。
> * 是一个一元函数，“-”符号作用于类型表示逆变，-A表明输入参数为A类型或A类型的父类，也就是说输入的参数应为A的子集，具有“部分”的含义。
> * 函数有可能“偏”离了A定义域(Type)类型，而成为值域B, +表明可以是B或B的子类，具有“全部”的含义。

* 代码示例
```scala
val singal :PartialFunction[Int ,Int]={
    case x if x >1 =>1
    case x if x < -1 => -1
  }
```
> 分析：
>> 偏函数和其它函数一样，也定义了apply方法，apply方法会从匹配到的模式计算函数值。也添加了另外一个方法“def isDefinedAt(a: A):Boolean”，isDefinedAt方法决定了该方法的参数是否在给定的偏函数的定义域内，如果返回结果为true，表示在，否则不在。上面的例子中就没有处理1,0,-1的情况。
* 应用场景
> 1. 对某些值现在还无法给出具体的操作（即需求还不明朗），也有可能存在几种处理方式（视乎具体的需求），我们可以先对需求明确的部分进行定义,然后根据具体情况补充对其他域的定义，比如 :

```scala
   val new_singal1:PartialFunction[Int,Int]=singal.orElse{
      case x if x==0 => 0
    }
   new_singal1(0)  //0
```
> 2. 对定义域进行一定的偏移
```scala
   val new_singal2:Function1[Int,Int]=singal.compose{
      case x => x-1;
   }
  singal2(2) //error
```
> 3. 可以用andThen将两个相关的偏函数串接起来
```scala
   val another_signal: PartialFunction[Int, Int] = {
    case 0 =>  0
    case x if x > 0 => x - 1
    case x if x < 0 => x + 1
  }
  val all_signal= another_signal andThen singal
  all_signal(5) //1
```
## 柯里化
* 定义：
> 将原来接受两个参数的函数转变成新的接受一个参数的函数的过程，新的函数返回一个以原有第二个参数为参数的函数
```scala
   //定义一个方法
    def m(x:Int,y:Int)=x+y;
    //柯里化
    def m1(x:Int)(y:Int)=x+y;
    //演变过程
    def m2(x:Int)=(y:Int)=>x+y;

    println(m1(2)(3))
```