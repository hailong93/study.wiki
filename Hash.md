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