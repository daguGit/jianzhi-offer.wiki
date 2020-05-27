## 题目
链表中环的入口结点
## 描述
给一个链表，若其中包含环，请找出该链表的环的入口结点，否则，输出null。
## 思路
 1：怎样判断一个链表有环  
 -A:使用快慢指针，slow、fast;slow=slow.next,fast=fast.next.next;  
 -B:当slow==fast时，证明有环  
 2：找到链表环的入口：  
 -A:设起点为A，环起点为B，到C点相遇，则（AB+BC）*2=AB+BC+CB+BC,所以AB+BC=BC+CB，即AB=CB  
 -B:当两个点相遇后，设置p为head，随着slow走，当p==slow时，即为环的起点；  
 ![img](./images/Jo-55-EntryNodeOfLoop.png)
 
 例：
 如上图所示，A点为起点；fast、slow同时从A点开始 (-1,-1)->(0,1)->(1,3)->(2,5)->(3,1)->(4,3)->(5,5) 最终，fast的步数-slow的步数=6时第一次相遇。    
 如果链表中不含有环的话，快慢指针不会相遇；   
 如上图示：设起点为A，环起点为B，到C点相遇，slow走的步数*2 = fast走的步数，即（AB+BC）*2=AB+BC+CB+BC，所以 AB+BC=BC+CB，即AB=CB，这样当两个点相遇后，设置p为head，随着slow走，当p==slow时，即为环的起点；  
 
 

## 代码
```
略
```