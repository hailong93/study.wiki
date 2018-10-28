# 简介
# 实战开发一个红黑树
>## 添加一个新元素
>1. 2-3树中添加一个元素
>* 添加2-节点，形成一个3-节点；
>* 添加进3-节点，暂时形成一个4-节点,再进行变形处理；
>* 新添加的节点开始永远是红色节点；
>![2-3树新加节点融合](https://github.com/hailong93/study/blob/master/pichers/2-3intert-new-node.png)
>* 左旋转：
>>当新添加的元素x比当前节点node还要大时，就要进行左旋转（**注意：左旋转不包含进行平衡的操作**）
```java
node.right = x.left
x.left=node
x.coler = node.color
node.color = RED
```
 >           node                           x
 >           / \                           /   \
 >          T1   x         向左旋转        node T3
 >              / \                       / \
 >             T2 T3      - - - - - ->   T1 T2
   