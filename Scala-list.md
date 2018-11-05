## List(列表)
* 简介
> Scala 列表类似于数组，它们所有元素的类型都相同，但是它们也有所不同：列表是不可变的，值一旦被定义了就不能改变，其次列表 具有递归的结构>（也就是链接表结构）而数组不是。
> 列表的元素类型 T 可以写成 List[T]。

> 不可变的：scala.collection.immutable

> 可变的：scala.collection.mutable
```scala
 val strList:List[String]=List("scala","array","list")
    val intList:List[Int]=List(1,3,5)
    val emptyList:List[Nothing]=List();
    val dim:List[List[Int]]=List(
      List(1,2,3),
      List(4,5,6),
      List(7,8,9)
    )
```
> 构造列表的两个基本
单位是 Nil 和 ::,Nil 也可以表示为一个空列表。上面的例子可改写为
```scala
    val strNil :List[String] ="scala"::( "array"::("list"::Nil))
    val intNil :List[Int]=1::(3::(4::Nil))
    val emptyNil:List[Nothing]=Nil
val dim = (1 :: (2 :: (3 :: Nil))) ::
          (4 :: (5 :: (6 :: Nil))) ::
          (7 :: (8 :: (9 :: Nil))) :: Nil
```
* 基本操作
> 1. head 返回列表第一个元素
> 2. tail 返回一个列表，包含除了第一元素之外的其他元素
> 3. isEmpty 在列表为空时返回true
> 4. 连接链表。可以使用 ::: 运算符或 List.:::() 方法或 List.concat() 方法来连接两个或多个列表
```scala
   val site1 = "Runoob" :: ("Google" :: ("Baidu" :: Nil))
      val site2 = "Facebook" :: ("Taobao" :: Nil)
      // 使用 ::: 运算符
      var fruit = site1 ::: site2
      println( "site1 ::: site2 : " + fruit )  
      // 使用 List.:::() 方法
      fruit = site1.:::(site2)
      println( "site1.:::(site2) : " + fruit )
      // 使用 concat 方法
      fruit = List.concat(site1, site2)
      println( "List.concat(site1, site2) : " + fruit  )

     代码执行结果：
     site1 ::: site2 : List(Runoob, Google, Baidu, Facebook, Taobao)
     site1.:::(site2) : List(Facebook, Taobao, Runoob, Google, Baidu)
     List.concat(site1, site2) : List(Runoob, Google, Baidu, Facebook, Taobao)
```
* 创建重复数量的元素列表
> 可以使用 List.fill() 方法来创建一个指定重复数量的元素列表
```scala
object Test {
   def main(args: Array[String]) {
      val site = List.fill(3)("Runoob") // 重复 Runoob 3次
      println( "site : " + site  )

      val num = List.fill(10)(2)         // 重复元素 2, 10 次
      println( "num : " + num  )
   }
}

执行结果为：
site : List(Runoob, Runoob, Runoob)
num : List(2, 2, 2, 2, 2, 2, 2, 2, 2, 2)
```
* 通过给定的函数创建列表
> List.tabulate() 方法是通过给定的函数来创建列表。
> 方法的第一个参数为元素的数量，可以是二维的，第二个参数为指定的函数，我们通过指定的函数计算结果并返回值插入到列表中，起始值为 0
```scala
object Test {
   def main(args: Array[String]) {
      // 通过给定的函数创建 5 个元素
      val squares = List.tabulate(6)(n => n * n)
      println( "一维 : " + squares  )

      // 创建二维列表
      val mul = List.tabulate( 4,5 )( _ * _ )      
      println( "多维 : " + mul  )
   }
}

执行结果为：
一维 : List(0, 1, 4, 9, 16, 25)
多维 : List(List(0, 0, 0, 0, 0), List(0, 1, 2, 3, 4), List(0, 2, 4, 6, 8), List(0, 3, 6, 9, 12))
```