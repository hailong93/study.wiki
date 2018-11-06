## Map映射
* 简介
> Map(映射)是一种可迭代的键值对（key/value）结构。
> 所有的值都可以通过键来获取。
> Map 中的键都是唯一的。
> Map 也叫哈希表（Hash tables）。
> Map 有两种类型，可变与不可变，区别在于可变对象可以修改它，而不可变对象不可以。
> 默认情况下 Scala 使用不可变 Map。如果你需要使用可变集合，你需要显式的引入 import scala.collection.mutable.Map 类
> 在 Scala 中 你可以同时使用可变与不可变 Map，不可变的直接使用 Map，可变的使用 mutable.Map。
* 示例
```scala
// 空哈希表，键为字符串，值为整型
var A:Map[Char,Int] = Map()
// Map 键值对演示
val colors = Map("red" -> "#FF0000", "azure" -> "#F0FFFF")
A += ('I' -> 1)
A += ('J' -> 5)
A += ('K' -> 10)
A += ('L' -> 100)
```