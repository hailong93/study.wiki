## 偏应用函数
* 含义
> 偏应用函数是指在调用函数时，有意缺少部分参数的函数。如下：
```scala
  def m2(x:Int,y:Int,z:Int):Int={
    x+y+z
  }
  //调用
  val a = (2,_:Int,_:Int)
  println(a(3,6))
```
