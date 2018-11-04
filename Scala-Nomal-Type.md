## 字符串
* 字符串的格式化
> String 类中你可以使用 printf() 方法来格式化字符串并输出，String format() 方法可以返回 String 对象而不是 PrintStream 对象。以下实例演示了 printf() 方法的使用：
```scala
object String {
  def main(args: Array[String]): Unit = {
    val s:String ="ni hao";
    val a:Int =4;
    val b:Float = 5.0f;
    var pf = printf("字符串为：%s,整形类型为:%d,浮点型为：%f",s,a,b)
    println(pf)
  }
}
```
* 常用方法
| Name | Academy | score | 
|- | :-: | -: |
| Harry Potter | Gryffindor| 90 | 
| Hermione Granger | Gryffindor | 100 | 
| Draco Malfoy | Slytherin | 90 |

|Tables|Are|Cool|
|:--|:--|
| col 3 is | right-aligned | $1600 |
| col 2 is | centered | $12 |
| zebra stripes | are neat | $1 |
