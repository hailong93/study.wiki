# trait特质
* 在创建的对象的时候可以动态的混入多个特质
```scala
trait MyTrait {
  def hello(name:String)={
    println(name)
  }

  def getSomething(name:String)={
    println("get name is:"+name)
  }
}

class Student{

}
object Student {
  def main(args: Array[String]): Unit = {
    val s = new Student() with MyTrait
    s.hello("li ming")
  }
}

结果为： li ming
```