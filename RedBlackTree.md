# 简介
>* 是一种二分搜索树，每个节点或者是红色的，或者是黑色的
>* 根节点是黑色的；
>* 每个叶子节点是黑色的；
>* 如果一个节点是红色的，那么他的孩子节点都是黑色的；
>* 从任意一个节点到叶子节点，经过的黑色节点是一样的。
# 红黑树与2-3树的等价性
## 2-3树
>* 满足二分搜索树的基本性质;
>* 节点可以存放一个元素或者两个元素，每个节点有两个孩子或者三个孩子。
>* 是绝对平衡的树。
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
            node                           x
            / \                           /   \
           T1   x         向左旋转        node T3
               / \                       / \
              T2 T3      - - - - - ->   T1 T2
>* 颜色翻转右旋转：
>> **颜色反转**：(flipcolors)当向一个三节点的节点的右侧添加一个节点时，此时中间的为黑色，两边的为红色，此时需要把中间的改为红色去做融合，两边的为黑色。代码如下：
 ```java
    node.color =RED;
    node.left.color=BLACK;
    node.right.color=BLACK;
```
>> **右旋转**：当向一个三节点的节点node的左侧x的左侧添加一个节点时，需要右旋转。代码如下：
```java
    node.left = T1;
    x.right=node;
    x.color = node.color;
    node.color=RED;
```
>* 添加一个元素的总流程：
>>1. 左旋转
>>2. 右旋转
>>3. 颜色反转



>>![2-3树新加节点最复杂的流程](https://github.com/hailong93/study/blob/master/pichers/redBlackAddNewNodeFlew.png)
```java
    ...
    if(isRed(node.right) && !isRed(node.left))
      node =lefRotate(node);//左旋转
    if(!isRed(node.right) && isRed(node.left.left))
      node =rightRotate(node);//右旋转
    if(isRed(node.right) && isRed(node.left))
      node =flipColors(node);//右旋转
```
>> * 红黑树失去了平衡性，但是在统计方面性能更优，但在添加节点和删除节点，avl树更优。
>> * 完整代码详见：
[RBTree.java](https://github.com/hailong93/study/blob/master/redblacktree/RBTree.java)

# 更多和红黑树的问题
1. 红黑树中删除节点
2. 本章实现红黑树是：左倾红黑树，也可以右倾红黑树。
3. 另一种统计性能优秀的树结构：splay tree（伸展树）
>>局部性原理：刚被访问的内容下次高概率被再次访问。
4. 红黑树的其他实现：算法导论中的红黑树的实现。