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
* 常用方法

| index | FunctionDesp |
|- |- |
| 1 | def +:(elem: A): List[A] 为列表预添加元素 |
| 2 | def ::(x: A): List[A] 在列表开头添加元素 |
| 3 | def :::(prefix: List[A]): List[A] 在列表开头添加指定列表的元素 |
| 4 | def :+(elem: A): List[A] 复制添加元素后列表。 |
| 5 | def addString(b: StringBuilder): StringBuilder 将列表的所有元素添加到 StringBuilder |
| 6 | def addString(b: StringBuilder, sep: String): StringBuilder 将列表的所有元素添加到 StringBuilder，并指定分隔符 |
| 7 | def apply(n: Int): A 通过列表索引获取元素 |
| 8 | def contains(elem: Any): Boolean 检测列表中是否包含指定的元素 |
| 9 | def copyToArray(xs: Array[A], start: Int, len: Int): Unit 将列表的元素复制到数组中。 |
| 10 | def distinct: List[A] 去除列表的重复元素，并返回新列表 |
| 11 | def drop(n: Int): List[A] 丢弃前n个元素，并返回新列表 |
| 12 | def dropRight(n: Int): List[A] 丢弃最后n个元素，并返回新列表 |
| 13 | def dropWhile(p: (A) => Boolean): List[A] 从左向右丢弃元素，直到条件p不成立 |
| 14 | def endsWith[B](that: Seq[B]): Boolean 检测列表是否以指定序列结尾 |
| 15 | def equals(that: Any): Boolean 判断是否相等 |
| 16 | def exists(p: (A) => Boolean): Boolean 判断列表中指定条件的元素是否存在。 |
| 17 | def filter(p: (A) => Boolean): List[A] 输出符号指定条件的所有元素。 |
| 18 | def forall(p: (A) => Boolean): Boolean 检测所有元素。 |
| 19 | def foreach(f: (A) => Unit): Unit 将函数应用到列表的所有元素 |
| 20 | def head: A 获取列表的第一个元素 |
| 21 | def indexOf(elem: A, from: Int): Int 从指定位置 from 开始查找元素第一次出现的位置 |
| 22 | def init: List[A] 返回所有元素，除了最后一个 |
| 23 | def intersect(that: Seq[A]): List[A] 计算多个集合的交集 |
| 24 | def isEmpty: Boolean 检测列表是否为空 |
| 25 | def iterator: Iterator[A] 创建一个新的迭代器来迭代元素 |
| 26 | def last: A 返回最后一个元素 |
| 27 | def lastIndexOf(elem: A, end: Int): Int 在指定的位置 end 开始查找元素最后出现的位置 |
| 28 | def length: Int 返回列表长度 |
| 29 | def map[B](f: (A) => B): List[B] 通过给定的方法将所有元素重新计算 |
| 30 | def max: A 查找最大元素 |
| 31 | def min: A 查找最小元素 |
| 32 | def mkString: String 列表所有元素作为字符串显示 |
| 33 | def mkString(sep: String): String 使用分隔符将列表所有元素作为字符串显示 |
| 34 | def reverse: List[A] 列表反转 |
| 35 | def sorted[B >: A]: List[A] 列表排序 |
| 36 | def startsWith[B](that: Seq[B], offset: Int): Boolean 检测列表在指定位置是否包含指定序列 |
| 37 | def sum: A 计算集合元素之和 |
| 38 | def tail: List[A] 返回所有元素，除了第一个 |
| 39 | def take(n: Int): List[A] 提取列表的前n个元素 |
| 40 | def takeRight(n: Int): List[A] 提取列表的后n个元素 |
| 41 | def toArray: Array[A] 列表转换为数组 |
| 42 | def toBuffer[B >: A]: Buffer[B] 返回缓冲区，包含了列表的所有元素 |
| 43 | def toMap[T, U]: Map[T, U] List 转换为 Map |
| 44 | def toSeq: Seq[A] List 转换为 Seq |
| 45 | def toSet[B >: A]: Set[B] List 转换为 Set |
| 46 | def toString(): String 列表转换为字符串 |