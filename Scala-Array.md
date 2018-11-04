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
* 常用方法

| index | FunctionDesp |
|- |- |
|1  |  def concat[T]( xss: Array[T]* ): Array[T] 合并数组 |
|2  |  def copy( src: AnyRef, srcPos: Int, dest: AnyRef, destPos: Int, length: Int ): Unit 复制一个数组到另一个数组上。相等于 Java's System.arraycopy(src, srcPos, dest, destPos, length)。 |
|3  |  def empty[T]: Array[T] 返回长度为 0 的数组 |
|4  |  def iterate[T]( start: T, len: Int )( f: (T) => T ): Array[T] 返回指定长度数组，每个数组元素为指定函数的返回值。以上实例数组初始值为 0，长度为 3，计算函数为a=>a+1：scala> Array.iterate(0,3)(a=>a+1)res1: Array[Int] = Array(0, 1, 2) |
|5  |  def fill[T]( n: Int )(elem: => T): Array[T] 返回数组，长度为第一个参数指定，同时每个元素使用第二个参数进行填充。 |
|6  |  def fill[T]( n1: Int, n2: Int )( elem: => T ): Array[Array[T]] 返回二数组，长度为第一个参数指定，同时每个元素使用第二个参数进行填充。 |
|7  |  def ofDim[T]( n1: Int ): Array[T] 创建指定长度的数组 |
|8  |  def ofDim[T]( n1: Int, n2: Int ): Array[Array[T]] 创建二维数组 |
|9  |  def ofDim[T]( n1: Int, n2: Int, n3: Int ): Array[Array[Array[T]]] 创建三维数组 |
|10 |  def range( start: Int, end: Int, step: Int ): Array[Int] 创建指定区间内的数组，step 为每个元素间的步长 |
|11 |  def range( start: Int, end: Int ): Array[Int] 创建指定区间内的数组 |
|12 |  def tabulate[T]( n: Int )(f: (Int)=> T): Array[T] 返回指定长度数组，每个数组元素为指定函数的返回值，默认从 0 开始。以上实例返回 3 个元素：scala> Array.tabulate(3)(a => a + 5) res0: Array[Int] = Array(5, 6, 7) |
|13 |  def tabulate[T]( n1: Int, n2: Int )( f: (Int, Int ) => T): Array[Array[T]] 返回指定长度的二维数组，每个数组元素为指定函数的返回值，默认从 0 开始 |
