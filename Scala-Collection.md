## 简介
> Scala提供了一套很好的集合实现，提供了一些集合类型的抽象。
> Scala 集合分为可变的和不可变的集合。
> 可变集合可以在适当的地方被更新或扩展。这意味着你可以修改，添加，移除一个集合的元素。
> 而不可变集合类，相比之下，永远不会改变。不过，你仍然可以模拟添加，移除或更新操作。但是这些操作将在每一种情况下都返回一个新的集合，同时使原来的集合不发生改变。
* [Scala-list](https://github.com/hailong93/study/wiki/Scala-list)
* [Scala-set](https://github.com/hailong93/study/wiki/Scala-set)
* [Scala-map](https://github.com/hailong93/study/wiki/Scala-map)
* [Scala-tuple](https://github.com/hailong93/study/wiki/Scala-tuple)
* [Scala-option](https://github.com/hailong93/study/wiki/Scala-option)
* [Scala-Iterator](https://github.com/hailong93/study/wiki/Scala-Iterator)

* 并行化集合
> 获取
```scala
val list = List(1,23,4)
val pl = list.par
```
> 使用并行化结合需要注意：fold agregate 等方法
