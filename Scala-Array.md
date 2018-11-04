## scala 数组
* 简介
> Scala 语言中提供的数组是用来存储固定大小的同类型元素。
* 声明
> 1. 给定空间
```scala
   var z:Array[String] = new Array[String](3)

   或

   var z = new Array[String](3)
```
> 2. 直接赋值
```scala
   var z = Array("Runoob", "Baidu", "Google")
```
* 赋值
> 同 java
* 基本操作
```scala
   object Test {
   def main(args: Array[String]) {
      var myList = Array(1.9, 2.9, 3.4, 3.5)
      
      // 输出所有数组元素
      for ( x <- myList ) {
         println( x )
      }

      // 计算数组所有元素的总和
      var total = 0.0;
      for ( i <- 0 to (myList.length - 1)) {
         total += myList(i);
      }
      println("总和为 " + total);

      // 查找数组中的最大元素
      var max = myList(0);
      for ( i <- 1 to (myList.length - 1) ) {
         if (myList(i) > max) max = myList(i);
      }
      println("最大值为 " + max);
    
   }
}
```
* 多维数组
>> * 定义：
>> 多维数组一个数组中的值可以是另一个数组，另一个数组的值也可以是一个数组。矩阵与表格是我们常见的二维数组。
以下是一个定义了二维数组的实例
```scala
var array3 =  ofDim[Int](3,3)
```
>> * 操作：
```scala
import Array._
object Test {
   def main(args: Array[String]) {
      var myMatrix = ofDim[Int](3,3)
      
      // 创建矩阵
      for (i <- 0 to 2) {
         for ( j <- 0 to 2) {
            myMatrix(i)(j) = j;
         }
      }
      
      // 打印二维阵列
      for (i <- 0 to 2) {
         for ( j <- 0 to 2) {
            print(" " + myMatrix(i)(j));
         }
         println();
      }
    
   }
}
```
* 合并数组
> 使用 concat() 方法来合并两个数组，concat() 方法中接受多个数组参数
```scala
var array4 = concat(array1,array2)
    for(a <- array4){
      print(a)
    }
```
* 区间数组
> 使用range() 方法来生成一个区间范围内的数组。range() 方法最后一个参数为步长，默认为 1
```scala
import Array._
object Test {
   def main(args: Array[String]) {
      var myList1 = range(10, 20, 2)
      var myList2 = range(10,20)

      // 输出所有数组元素
      for ( x <- myList1 ) {
         print( " " + x )
      }
      println()
      for ( x <- myList2 ) {
         print( " " + x )
      }
   }
}

执行结果
10 12 14 16 18
10 11 12 13 14 15 16 17 18 19
```