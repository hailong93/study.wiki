# 简介
 * 引入问题
> 给定一个字符串，找到它的第一个不重复的字符，并返回它的索引。如果不存在则返回-1，可认定字符串中只包含小写字母。代码如下：
```java
  public int firstUniqChar(String s){
        int [] freq = new int[26];
        for(int i=0;i<s.length();i++){
            freq[s.charAt(i)-'a'] ++;
        }
        for(int i=0;i<s.length();i++){
            if(freq[s.charAt(i)-'a']==1){
                return i;
            }
        }
        return -1;
    }
```
* 其中int[26]freq 就是一个哈希表！每一个字符都和一个索引相对应。
![solution387-hash](https://github.com/hailong93/study/blob/master/pichers/solution387-hash.png)
> 并且时间复杂度都是O(1)的查找操作。
>
> 其中f(ch) =ch -'a' 称为**哈希函数**，难点就是设计一个 “键”转换为“索引”的哈希函数。
>
> 如果设计的哈希表是一一对应的关系，则不存在**哈希冲突**的问题，否则则会出现哈希冲突问题。
# 哈希函数的设计
1.**概述**
>* 键通过哈希函数得到的“索引”分布的越均匀越好；
>* 对于一些特殊的领域，有特殊领域的哈希函数设计，甚至有专门的论文；
>* 本文主要关注是哈希函数的设计原则；

2.**类型**
>* 整型
>> 小范围正整数直接使用；
>> 小范围负整数进行偏移  -100 ~ 100 ---> 0~200
>> 大整数：比如身份证号，通常做法：取模，取后四位，等同于mod 10000。但是取后六位就有问题。通常的做法是模一个素数。

>* 浮点型
>> 在计算机中都是32位或者64位的二进制表示，只不过计算中解析成了浮点数。然后转成整型处理
![flotHashDesign](https://github.com/hailong93/study/blob/master/pichers/hashtableDesing.png)
>
>* 字符串
>> 转成整数处理
>
>> 166 = 1 * 10^2 + 6*10^1 +6*10^0
>
>> code = c * 26^3 + o * 26^2 + d * 26^1 + e * 26^0，推而广之：
>
>> hash(code) = (c * B^3 + o * B^2 + d * B^1 + e * B^0)%M，即：
>
>> hash(code) = ((((c * B) + o) * B + d) * B + e)%M，为了防止整型溢出，最终：
>
>> hash(code) = ((((c % M)*B + o) % M * B + d) % M * B + e)%M
```java
   int hash =0;
   for(int i=0;i<s.length;i++){
     hash = (hash *B +s.charAt(i)) % M;
   }
```
>
>* 复合类型
>> 也可以转成整型去处理。


3.**原则**
>* 一致性：如果a==b,则hash(a)==hash(b)
>* 高效性：计算高效简便
>* 均匀性：哈希均匀分布
# java 中的hashCode
# 哈希冲突的处理
>* 链地址法(Separate Chaining)
>
![](https://github.com/hailong93/study/blob/master/pichers/separateChaining.png)
![](https://github.com/hailong93/study/blob/master/pichers/separateChaining2.png)
