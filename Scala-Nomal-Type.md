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

| index | FunctionDesp |
|- | :-: |
| 1 | char charAt(int index) 返回指定位置的字符|
| 2 | int compareTo(Object o) 比较字符串与对象 |
| 3 | int compareTo(String anotherString) 按字典顺序比较两个字符串 |
| 4 | int compareToIgnoreCase(String str) 按字典顺序比较两个字符串，不考虑大小写|
| 5 | String concat(String str) 将指定字符串连接到此字符串的结尾 |
| 6 | boolean contentEquals(StringBuffer sb) 将此字符串与指定的 StringBuffer 比较。 |
| 7 | static String copyValueOf(char[] data) 返回指定数组中表示该字符序列的 String|
| 8 | int compareTo(Object o) 比较字符串与对象 |
| 9 | int compareTo(String anotherString) 按字典顺序比较两个字符串 |
| 10| char charAt(int index) 返回指定位置的字符|
| 11| int compareTo(Object o) 比较字符串与对象 |
| 12| int compareTo(String anotherString) 按字典顺序比较两个字符串 |
| 13| char charAt(int index) 返回指定位置的字符|
| 14| int compareTo(Object o) 比较字符串与对象 |
| 15| int compareTo(String anotherString) 按字典顺序比较两个字符串 |
