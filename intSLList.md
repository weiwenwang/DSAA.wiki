### 1.intSLList

	单向链表

### 2.头文件

```
    IntSLLNode(); // 构造函数，生成一个空节点

    /**
    * 构造函数，生成一个节点，值为el，当前最新节点作为新节点的下一个节点
    */
    IntSLLNode(int el, IntSLLNode *ptr = 0);


    int info; // 节点值
    IntSLLNode *next; // 节点的下一个节点
```