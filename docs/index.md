---
title: BUPT 国际学院数据结构练习题库
layout: doc
sidebar: true
outline: true
---

<div class="home-hero" id="home">
  <div class="home-eyebrow">BUPT INTERNATIONAL SCHOOL · DATA STRUCTURES</div>
  <h1>数据结构 · 练习题库</h1>
  <p class="home-subtitle">BUPT 国际学院 数据结构 练习题整理<br>线性结构 · 树 · 图 · 排序 · 散列 · KMP</p>
  <div class="home-actions">
    <a class="action-primary" href="#linear">开始学习 ↓</a>
    <a href="https://pintia.cn/" target="_blank" rel="noopener noreferrer">PTA 练习平台 ↗</a>
    <a href="https://github.com/leshanlaoying" target="_blank" rel="noopener noreferrer">我的 GitHub ↗</a>
    <a class="action-pink" href="https://xhslink.cn/o/2hqnD4Jm8ue/" target="_blank" rel="noopener noreferrer">我的小红书 ↗</a>
  </div>
</div>

<div class="info-panel" id="updates">
  <strong>📅 最新更新时间</strong>
  <p>2026 年 12 月 27 日  （目前已经全部更新，祝大家期末考试顺利！！！）</p>
</div>

<div class="info-panel" id="about">
  <strong>👋 关于作者</strong>
  <p>HELLO 我是【流水落花春去也】</p>
  <p>欢迎来到 BUPT 国际学院数据结构练习题库！这里按照课程知识点整理练习题，方便查阅与复习。</p>
  <p>如果阅读过程中发现任何错误，或对解题思路有任何疑问，欢迎通过邮件与我联系。我的邮箱是：chenshufan@bupt.edu.cn</p>
</div>

## 01 · 线性结构 {#linear}

<span class="chapter-pill">LINEAR STRUCTURES</span>


### 1.1 Balancing Symbols {#linear-1}

<div class="problem-tag">练习题 · 线性结构 · 栈</div>

**题目描述**

Balancing symbols: Check if parenthesis `()`, brackets `[]`, and braces `{}` are balanced.

**输入格式**

1 line

An expression includes variables and symbols. The max length is 50.

**输出格式**

1 line

If all the `()` `[]` `{}` are balanced, then output `0`.

If `()` are not balanced, output `1`; If `[]` not balanced, output `2`; If `{}` not balanced, output `3`.

If more than one symbol are not balanced, output corresponding numbers, sort them in ascending order and divide them by comma.

**输入样例**

```text:line-numbers
{a*(b-c)-x/2]
```

**输出样例**

```text:line-numbers
2,3,
```
**思路分析**

括号匹配问题自动想到栈，但题目比较简单，不用写栈的代码

用个`cnt`计数器就行，判断`cnt`会不会小于`0`


**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	char s[60];
	scanf("%s",s);
	int cnt1=0,cnt2=0,cnt3=0;
	int flag1=0,flag2=0,flag3=0;
	int i;
	for (i=0;s[i]!='\0';i++){
		if (s[i]=='('){
			cnt1++;
		}else if (s[i]==')'){
			cnt1--;
			if (cnt1<0){
				flag1=1;
			}
		}else if (s[i]=='['){
			cnt2++;
		}else if (s[i]==']'){
			cnt2--;
			if (cnt2<0){
				flag2=1;
			}
		}else if (s[i]=='{'){
			cnt3++;
		}else if (s[i]=='}'){
			cnt3--;
			if (cnt3<0){
				flag3=1;
			}
		}
	}
	if (cnt1!=0){
		flag1=1;
	}
	if (cnt2!=0){
		flag2=1;
	}
	if (cnt3!=0){
		flag3=1;
	}
	if (flag1==1){
		printf("1,");
	}
	if (flag2==1){
		printf("2,");
	}
	if (flag3==1){
		printf("3,");
	}
	if (flag1==0&&flag2==0&&flag3==0){
		printf("0");
	}
} 
```

---


### 1.2 Infix to Postfix Conversion {#linear-2}

<div class="problem-tag">练习题 · 线性结构 · 栈</div>

**题目描述**

Convert the infix expression to postfix expression.

**输入格式**

1 line.

A correct expression includes `+`, `-`, `*`, `/`, `(`, `)` and integers. Each integer is less than 10 and more than 0.

**输出格式**

2 lines.

The first line gives the result of expression. Keep 2 digits after the decimal point.

The second line gives the postfix expression. Use a blank space to divide every number and symbol. There is a blank space at the end of the line.

**输入样例**

```text:line-numbers
2*(3+4)/5
```

**输出样例**

```text:line-numbers
2.80
2 3 4 + * 5 / 
```

**思路分析**

用栈来实现，主要是入栈出栈规则：数字直接输出，左括号直接入栈，右括号使运算符依次出栈直到左括号（丢弃括号）；普通运算符入栈前，先弹出栈顶优先级大于或等于自己的运算符，最后将剩余运算符全部出栈。

要写一个`prior`函数判断优先级

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
char stack[10000];
int top=0;
void push(char c){
	stack[top++]=c;
}
char pop(){
	return stack[--top];
}
char stacktop(){
	return stack[top-1];
}
int isempty(){
	if (top>0){
		return 0;
	}else{
		return 1;
	}
}
double mystack[10000];
int top1=0;
void push1(double x){
	mystack[top1++]=x;
}
double pop1(){
	return mystack[--top1];
}
double mystacktop(){
	return mystack[top1-1];
}
int prior(char c){
	if (c=='('){
		return 0;
	}else if (c=='+'||c=='-'){
		return 1;
	}else if (c=='*'||c=='/'){
		return 2;
	}
}
int main(){
	char s[10000];
	scanf("%s",s);
	char a[10000];
	int p=0;
	int i,flag=0;
	for (i=0;s[i]!='\0';i++){
		if (s[i]>'0'&&s[i]<='9'){
			a[p++]=s[i];
		}else if (s[i]=='('){
			push(s[i]);
		}else if (s[i]==')'){
			char ch=pop();
			while (ch!='('){
				a[p++]=ch;
				ch=pop();
			}
		}else {
			while (isempty()!=1&&stacktop()!='('&&prior(stacktop())>=prior(s[i])){
				char ch=pop();

				a[p++]=ch;
			}
			push(s[i]);
		}
	}
	while (isempty()!=1){
		char ch=pop();
		a[p++]=ch;
	}
	a[p]='\0';
	for (i=0;a[i]!='\0';i++){
		if (a[i]>='1'&&a[i]<='9'){
			push1(a[i]-'0');
		}else if (a[i]=='+'){
			double t1=pop1();
			double t2=pop1();
			push1(t1+t2);
		}else if (a[i]=='-'){
			double t1=pop1();
			double t2=pop1();
			push1(t2-t1);
		}else if (a[i]=='*'){
			double t1=pop1();
			double t2=pop1();
			push1(t1*t2);
		}else if (a[i]=='/'){
			double t1=pop1();
			double t2=pop1();
			push1(1.0*t2/t1);
		}
//		printf("%.2f\n",mystacktop());
	}
	printf("%.2f\n",mystacktop());
	for (i=0;a[i]!='\0';i++){
		if (i==0){
			printf("%c",a[i]);
		}else {
			printf(" %c",a[i]);
		}
	}
	printf("\n");
}
```

---



### 1.3 Central List {#linear-3}

<div class="problem-tag">练习题 · 线性结构 · 数组</div>

**题目描述**

If a list is central symmetry, it is called a central list. For example, `1->3->5->7->9->7->5->3->1` is a central list.

Give you a sequence of numbers, form a link list and then judge whether it is a central list.

**输入格式**

A sequence of numbers separated by comma.

**输出格式**

If it is a central list, output `Yes`, otherwise `No`.

**输入样例**

```text:line-numbers
1,3,5,7,9,7,5,3,1,
```

**输出样例**

```text:line-numbers
Yes
```

**思路分析**

直接判断回文就行，直接用数组

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
    int a[1000];
    int cnt=0;
    int x;
    while (scanf("%d",&x)!=EOF){
        a[cnt++]=x;
        getchar();
    }
    int i,flag=0;
    for (i=0;i<cnt;i++){
        if (a[i]!=a[cnt-1-i]){
            flag=1;
            break;
        }
    }
    if (flag==0){
        printf("Yes\n");
    }else if (flag==1){
        printf("No\n");
    }
}
```

---


### 1.4 Who Is the Last? {#linear-4}

<div class="problem-tag">练习题 · 线性结构 · 队列</div>

**题目描述**

There are N people, numbered from 1 to N, sitting around in a circle. Counted from the NO.1, the M th people should leave the game. Then, from the next one, the counting loop will go on. After several loops, there will be only one guy left.

Writing a program to calculate who is the last people.

**输入格式**

Two integers, separated by commas. The first integer represents N individuals (`0 < N`), the second integer represents M (`0 < M <= N`).

**输出格式**

N integers, separated by commas. These numbers indicate the order of the person to leave the circle, with their numbers.

**输入样例**

```text:line-numbers
5,1
```

**输出样例**

```text:line-numbers
2,4,1,5,3
```

**思路分析**

经典的约瑟夫问题，手写一个队列模拟

报数就先出队，若是倍数就输出，否则再队尾入队

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int q[1000];
int front=0,rear=-1;
void push(int x){
    q[++rear]=x;
}
int pop(){
    return q[front++];
}
int isempty(){
    if (rear>=front){
        return 0;
    }else {
        return 1;
    }
}
int main(){
    int n,m,i;
    scanf("%d",&n);
    getchar();
    scanf("%d",&m);
    int cnt=0;
    for (i=1;i<=n;i++){
        push(i);
    }
    int flag=0;
    while (isempty()!=1){
        cnt++;
        if (cnt%(m+1)!=0){
            int t=pop();
            push(t);
        }else if (cnt%(m+1)==0){
            int t=pop();
            if (flag==0){
                printf("%d",t);
                flag++;
            }else {
                printf(",%d",t);
            }
        }
    }
    printf("\n");
}
```

---


## 02 · 树 {#tree}

<span class="chapter-pill">TREES</span>


### 2.1 树的遍历 {#tree-1}

<div class="problem-tag">练习题 · 树 · 二叉树</div>

**题目描述**

给定一棵二叉树的后序遍历和中序遍历，请你输出其层序遍历的序列。这里假设键值都是互不相等的正整数。

**输入格式**

输入第一行给出一个正整数 `N`（≤30），是二叉树中结点的个数。

第二行给出其后序遍历序列。

第三行给出其中序遍历序列。

数字间以空格分隔。

**输出格式**

在一行中输出该树的层序遍历的序列。数字间以 1 个空格分隔，行首尾不得有多余空格。

**输入样例**

```text:line-numbers
7
2 3 1 5 7 6 4
1 2 3 4 5 6 7
```

**输出样例**

```text:line-numbers
4 1 6 3 5 7 2
```

**思路分析**

拿着后序中最后一个数到中序中找，这是根节点，左右分别是两棵字树

类似递归的找，`find`函数传入后序、中序两端端点

因为要层序遍历，用队列实现


**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int post[40]={0};
int in[40]={0};
int n;
struct node {
    int l1,r1,l2,r2;
};
struct node q[1000];
int rear=-1,front=0;
int find(int post_l,int post_r,int in_l,int in_r){
    int i,index;
    for (i=in_l;i<=in_r;i++){
        if (in[i]==post[post_r]){
            index=i;
            break;
        }
    }
    return index;
}
int main(){
    scanf("%d",&n);
    int i;
    for (i=1;i<=n;i++){
        scanf("%d",&post[i]);
    }
    for (i=1;i<=n;i++){
        scanf("%d",&in[i]);
    }
    q[++rear]=(struct node){1,n,1,n};
    int flag=0;
    while (rear>=front){
        struct node u=q[front++];
        if (u.l1>u.r1||u.l2>u.r2){
            continue;
        }
        if (flag==0){
            printf("%d",post[u.r1]);
            flag++;
        }else {
            printf(" %d",post[u.r1]);
        }
        int index=find(u.l1,u.r1,u.l2,u.r2);
        q[++rear]=(struct node){u.l1,u.l1+index-u.l2-1,u.l2,index-1};
        q[++rear]=(struct node){u.l1+index-u.l2,u.r1-1,index+1,u.r2};
    }
}
```

---


### 2.2 交换二叉树中每个结点的左孩子和右孩子 {#tree-2}

<div class="problem-tag">练习题 · 树 · 二叉树</div>

**题目描述**

以二叉链表作为二叉树的存储结构，交换二叉树中每个结点的左孩子和右孩子。

**输入格式**

输入二叉树的先序序列。

提示：一棵二叉树的先序序列是一个字符串，若字符是 `#`，表示该二叉树是空树，否则该字符是相应结点的数据元素。

**输出格式**

输出有两行：

第一行是原二叉树的中序遍历序列；

第二行是交换后的二叉树的中序遍历序列。

**输入样例**

```text:line-numbers
ABC##DE#G##F###
```

**输出样例**

```text:line-numbers
CBEGDFA
AFDGEBC
```

**思路分析**

给二叉树的先序序列，所以递归地建树（因为要修改，要传一个二级指针）

再写一个中序遍历的函数

`exchange`函数交换左右子树，也是递归地交换（因为没有改变指针的值，所以不用二级指针）


**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
struct node {
    char data;
    struct node *l,*r;
};
void createbitree(struct node **t){
    char ch;
    scanf(" %c",&ch);
    if (ch=='#'){
        *t=NULL;
    }else {
        *t=(struct node *)malloc(sizeof(struct node));
        (*t)->data=ch;
        createbitree(&(*t)->l);
        createbitree(&(*t)->r);
    }
}
void inorder(struct node *t){
    if (t){
        inorder(t->l);
        printf("%c",t->data);
        inorder(t->r);
    }
}
void exchange(struct node *t){
    if (t){
        struct node *tmp=t->l;
        t->l=t->r;
        t->r=tmp;
        exchange(t->l);
        exchange(t->r);
    }
}
int main(){
    struct node *root;
    createbitree(&root);
    inorder(root);
    printf("\n");
    exchange(root);
    inorder(root);
}
```

---


### 2.3 玩转二叉树 {#tree-3}

<div class="problem-tag">练习题 · 树 · 二叉树</div>

**题目描述**

给定一棵二叉树的中序遍历和前序遍历，请你先将树做个镜面反转，再输出反转后的层序遍历的序列。

所谓镜面反转，是指将所有非叶结点的左右孩子对换。这里假设键值都是互不相等的正整数。

**输入格式**

输入第一行给出一个正整数 `N`（≤30），是二叉树中结点的个数。

第二行给出其中序遍历序列。

第三行给出其前序遍历序列。

数字间以空格分隔。

**输出格式**

在一行中输出该树反转后的层序遍历的序列。数字间以 1 个空格分隔，行首尾不得有多余空格。

**输入样例**

```text:line-numbers
7
1 2 3 4 5 6 7
4 1 3 2 6 5 7
```

**输出样例**

```text:line-numbers
4 6 1 7 5 3 2
```

**思路分析**

给了前序、中序，找点、分段，递归的构建节点，建树

`exchange`函数同上题，层序遍历用队列

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
int n;
int in[40],pre[40];
struct node {
	int data;
	struct node *l,*r;
};
struct node *buildtree(int il,int ir,int pl,int pr){
	if (pl>pr){
		return NULL;
	}
	struct node *root=(struct node *)malloc(sizeof(struct node));
	root->data=pre[pl];
	int i,index;
	for (i=il;i<=ir;i++){
		if (pre[pl]==in[i]){
			index=i;
			break;
		}
	}
	root->l=buildtree(il,index-1,pl+1,pl+index-il);
	root->r=buildtree(index+1,ir,pl+index-il+1,pr);
	return root;
}
void exchange(struct node *t){
	if (t){
		struct node *tmp=t->l;
		t->l=t->r;
		t->r=tmp;
		exchange(t->l);
		exchange(t->r);
	}
}
int main(){
	scanf("%d",&n);
	int i;
	for (i=1;i<=n;i++){
		scanf("%d",&in[i]);
	}
	for (i=1;i<=n;i++){
		scanf("%d",&pre[i]);
	}
	struct node *root=buildtree(1,n,1,n);
	exchange(root);
	struct node *q[1000];
	int rear=-1,front=0;
	q[++rear]=root;
	int cnt=0;
	while (rear>=front){
		struct node *u=q[front++];
		if (cnt==0){
			printf("%d",u->data);
			cnt++;
		}else {
			printf(" %d",u->data);
		}
		if (u->l!=NULL){
			q[++rear]=u->l;
		}
		if (u->r!=NULL){
			q[++rear]=u->r;
		}
	}
}
```

---

### 2.4 Binary Search Tree {#tree-4}

<div class="problem-tag">练习题 · 树 · 二叉搜索树</div>

**题目描述**

【Definition】A binary search tree is a binary tree. It may be empty. If it is not empty, it satisfies the following properties:

(1) Every node has a key which is an integer, and the keys are distinct.

(2) The keys in a nonempty left subtree must be smaller than the key in the root of the subtree.

(3) The keys in a nonempty right subtree must be larger than the key in the root of the subtree.

(4) The left and right subtrees are also binary search trees.

Give a sequence of distinct integers to build the binary search tree, and output the nodes on a particular level.

**输入格式**

3 lines.

The first line means the number of sequence. This number is more than 1 and less than 20.

The second line gives the sequence of distinct integers. The integers are divided by comma. You must build the tree according to the input order.

The third line means the number of level (`>=1`). The root node is located on level 1. And the children of the root are located on level 2. And so on.

**输出格式**

1 line.

A sequence of numbers divided by comma. The numbers represent the nodes on the given level from left to right.

If there is no node on the level, then output `-1`.

**输入样例**

```text:line-numbers
10
32,3,56,4,75,53,33,76,90,2,
3
```

**输出样例**

```text:line-numbers
2,4,53,75,
```

**思路分析**

`insert`函数，二叉搜索树递归地插入方式

输出特定一层，还是层序遍历，本质`bfs`，用队列实现

队列传参时，加一个参数记录层数

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
struct node {
	int data;
	struct node *l,*r;
};
struct node *insert(struct node *t,int x){
	if (t==NULL){
		struct node *newnode=(struct node*)malloc(sizeof(struct node));
		newnode->data=x;
		newnode->l=newnode->r=NULL;
		return newnode;
	}
	if (t->data>x){
		t->l=insert(t->l,x);
	}
	if (t->data<x){
		t->r=insert(t->r,x);
	}
	return t;
}
struct qnode {
	struct node *ptr;
	int level;
};
int main(){
	int n;
	scanf("%d",&n);
	struct node *root=NULL;
	while (n--){
		int x;
		scanf("%d",&x);
		root=insert(root,x);
		getchar();
	}
	int l;
	scanf("%d",&l);
	struct qnode q[1000];
	int rear=-1,front=0;
	q[++rear]=(struct qnode){root,1};
	int cnt=0;
	while (rear>=front){
		struct qnode u=q[front++];
		if (u.level==l){
			printf("%d,",u.ptr->data);
			cnt++;
		}
		if (u.ptr->l){
			q[++rear]=(struct qnode){u.ptr->l,u.level+1};
		}
		if (u.ptr->r){
			q[++rear]=(struct qnode){u.ptr->r,u.level+1};
		}
	}
	if (cnt==0){
		printf("-1");
	}
}
```

---


### 2.5 Traverse Binary Search Tree {#tree-5}

<div class="problem-tag">练习题 · 树 · 二叉搜索树</div>

**题目描述**

A binary search tree is a binary tree. It may be empty. If it is not empty, it satisfies the following properties:

(1) Every node has a key which is an integer, and the keys are distinct.

(2) The keys in a nonempty left subtree must be smaller than the key in the root of the subtree.

(3) The keys in a nonempty right subtree must be larger than the key in the root of the subtree.

(4) The left and right subtrees are also binary search trees.

Given a sequence of distinct integers to build the binary search tree, and traverse the tree by Preorder.

**输入格式**

1 line.

The line gives a sequence of distinct integers. These integers are separated by commas. The binary search tree must be built according to the input order of these integers.

**输出格式**

1 line.

One sequence of integers separated by commas. The sequence is the traversal result of the Preorder.

**输入样例**

```text:line-numbers
4,2,6,1,3,5,7,
```

**输出样例**

```text:line-numbers
4,2,1,3,6,5,7,
```

**思路分析**

结合了二叉搜索树的 `insert` 函数和二叉树的前序遍历。

有可能本地编译器不支持 EOF，直接 PTA 上提交就行。

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
struct node {
	int data;
	struct node *l,*r;
};
struct node *insert(struct node *t,int x){
	if (t==NULL){
		struct node *newnode=(struct node*)malloc(sizeof(struct node));
		newnode->data=x;
		newnode->l=newnode->r=NULL;
		return newnode;
	}
	if (t->data>x){
		t->l=insert(t->l,x);
	}
	if (t->data<x){
		t->r=insert(t->r,x);
	}
	return t;
}
void preorder(struct node *t){
	if (t){
		printf("%d,",t->data);
		preorder(t->l);
		preorder(t->r);
	}
}
int main(){
	struct node *root=NULL;
	int x;
	while ((scanf("%d",&x))!=EOF){
		getchar();
		root=insert(root,x);
	}
	preorder(root);
}
```

---


### 2.6 AVL Tree {#tree-6}

<div class="problem-tag">练习题 · 树 · 平衡二叉树</div>

**题目描述**

Inserting some numbers into an initially empty AVL tree. Show the AVL tree in preorder.

**输入格式**

1 line. Some distinct numbers separated by comma.

**输出格式**

1 line. The numbers separated by comma in preorder.

**输入样例**

```text
3,1,4,6,9,2,5,7,
```

**输出样例**

```text
3,1,2,6,4,5,9,7,
```

**思路分析**

要理解平衡二叉树的`树高`，`平衡因子`，`左单旋`，`右单旋`的概念，然后写代码实现

`insert`函数在插入后，如果不平衡了，则进行调整

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
struct avlnode {
	int data;
	int height;
	struct avlnode *l,*r;
};
int geth(struct avlnode *t){
	if (t==NULL){
		return 0;
	}else {
		return t->height;
	}
}
int getbf(struct avlnode *t){
	return geth(t->l)-geth(t->r);
}
void updateh(struct avlnode *t){
	int lh=geth(t->l);
	int rh=geth(t->r);
	t->height=lh>rh?lh+1:rh+1;
}
struct avlnode *r_rotate(struct avlnode *t){
	struct avlnode *r=t->r;
	t->r=r->l;
	r->l=t;
	updateh(t);
	updateh(r);
	return r;
}
struct avlnode *l_rotate(struct avlnode *t){
	struct avlnode *l=t->l;
	t->l=l->r;
	l->r=t;
	updateh(t);
	updateh(l);
	return l;
}
struct avlnode *insert(struct avlnode *t,int x){
	if (t==NULL){
		struct avlnode *newnode=(struct avlnode*)malloc(sizeof(struct avlnode));
		newnode->data=x;
		newnode->height=1;
		newnode->l=newnode->r=NULL;
		return newnode;
	}
	if (x<t->data){
		t->l=insert(t->l,x);
	}else if (x>t->data){
		t->r=insert(t->r,x);
	}
	updateh(t);
	if (getbf(t)>1&&getbf(t->l)>=0){
		return l_rotate(t);
	}else if (getbf(t)<-1&&getbf(t->r)<0){
		return r_rotate(t);
	}else if (getbf(t)>1&&getbf(t->l)<0){
		t->l=r_rotate(t->l);
		return l_rotate(t);
	}else if (getbf(t)<-1&&getbf(t->r)>=0){
		t->r=l_rotate(t->r);
		return r_rotate(t);
	}
	return t;
}
void preorder(struct avlnode *t){
	if (t){
		printf("%d,",t->data);
		preorder(t->l);
		preorder(t->r);
	}
}
int main(){
	struct avlnode *root=NULL;
	int x;
	while ((scanf("%d",&x))!=EOF){
		getchar();
		root=insert(root,x);
	}
	preorder(root);
}
```

---


### 2.7 Binary Heap {#tree-7}

<div class="problem-tag">练习题 · 树 · 二叉堆</div>

**题目描述**

We can build Binary Heaps by two methods, the first is to insert items one by one from the input; the second is to build a random binary tree all together from the input at first and then adjust the tree to a binary heap. (As described in book P.140)

Give a sequence of distinct integers to build two binary heaps in those two ways, and output the nodes on level order of each tree.

**输入格式**

2 lines.

The first line means the number of sequence. This number is not limited.

The second line gives the sequence of distinct integers. The integers are divided by comma. You must build the heap according to the input order.

**输出格式**

2 lines.

Two lines of sequence of numbers divided by comma. The numbers represent the nodes on the heap by level order. The first line is the result by inserting items one by one. The second is by building the tree all together and then adjusting.

**输入样例**

```text
5
3,5,4,2,1
```

**输出样例**

```text
1,2,4,5,3
1,2,4,3,5
```

**思路分析**

两种建堆方式，本质是会写两个函数`shiftdown`和`shiftup`

堆的层序遍历就是按脚标输出数组`heap`

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int size1=0,size2=0;
int heap1[1000],heap2[1000];
void shiftup(int n){
	int i,tmp=heap1[n];
	for (i=n;i>=2;i=i/2){
		if (tmp<heap1[i/2]){
			heap1[i]=heap1[i/2];
		}else {
			break;
		}
	}
	heap1[i]=tmp;
}
void shiftdown(int n){
	int parent=n,tmp=heap2[n];
	int child;
	while (1){
		child=2*parent;
		if (child>size2){
			break;
		}
		if (child+1<=size2&&heap2[child]>heap2[child+1]){
			child++;
		}
		if (tmp>heap2[child]){
			heap2[parent]=heap2[child];
			parent=child;
		}else {
			break;
		}
	}
	heap2[parent]=tmp;
}
int main(){
	int n,i,a[1000];
	scanf("%d",&n);
	for (i=1;i<=n;i++){
		scanf("%d",&a[i]);
		getchar();
	}
	for (i=1;i<=n;i++){
		heap1[i]=a[i];
		shiftup(i);
	}
	for (i=1;i<=n;i++){
		heap2[i]=a[i];
	}
	size2=n;
	for (i=size2/2+1;i>=1;i--){
		shiftdown(i);
	}
	for (i=1;i<=n;i++){
		printf("%d",heap1[i]);
		if (i!=n){
			printf(",");
		}
	}
	printf("\n");
	for (i=1;i<=n;i++){
		printf("%d",heap2[i]);
		if (i!=n){
			printf(",");
		}
	}
	printf("\n");
}
```

---


### 2.8 Binomial Queue {#tree-8}

<div class="problem-tag">练习题 · 树</div>

**题目描述**

Give a sequence of numbers (>0), build a Binomial Queue by inserting them one by one. At last output the k-th binomial tree (a multi-branches tree) by level order. If the k-th tree is null, output 0.

**输入格式**

Two lines.

The first line is the sequence of numbers (>0), separated by comma.

The second line is the number of the binomial tree to be output.

**输出格式**

One line, list all nodes of the k-th binomial tree by level order, separated by comma. If the k-th tree is null, output 0.

**输入样例**

```text
2,1,3,4,
2
```

**输出样例**

```text
1,2,3,4,
```

**思路分析**

得先了解一下二项队列的定义，只用实现插入就行

树用孩子兄弟保存法，每个节点有指针`fisrtchild` `nextsibling` `lastchild`

主要是实现函数`createnode` `conbinetrees` `insert`

读入数据得用`getchar`逐个读入

第一行判断读入结束是`ch=='\n'`

注意如果是空树的话，输出`0,`，后面还有一个逗号

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <stdlib.h>
struct node {
	int data;
	struct node *firstchild;
	struct node *nextsibling;
	struct node *lastchild;
};
struct node *trees[10000]={NULL};

struct node *createnode(int x){
	struct node *p=malloc(sizeof(struct node));
	p->data=x;
	p->firstchild=NULL;
	p->lastchild=NULL;
	p->nextsibling=NULL;
	return p;
}

struct node *combinetrees(struct node *t1,struct node *t2){
	if (t1->data>t2->data){
		struct node *tmp=t1;
		t1=t2;
		t2=tmp;
	}
	if (t1->firstchild==NULL){
		t1->firstchild=t2;
		t1->lastchild=t2;
	}else {
		t1->lastchild->nextsibling=t2;
		t1->lastchild=t2;
	}
	return t1;
}

void insert(int x){
	struct node *p=createnode(x);
	int k=0;
	while(trees[k]){
		p=combinetrees(p,trees[k]);
		trees[k]=NULL;
		k++;
	}
	trees[k]=p;
}

void levelorder(int x){
	if (trees[x]==NULL){
		printf("0,");
		return;
	}
	struct node *q[10000];
	int rear=-1,front=0;
	q[++rear]=trees[x];
	while (rear>=front){
		struct node *u=q[front++];
		printf("%d,",u->data);
		struct node *t=u->firstchild;
		while (t){
			q[++rear]=t;
			t=t->nextsibling;
		}
	}
}

int main(){
	int num=0;
	int ch;
	while (1){
		ch=getchar();
		if (ch>='0'&&ch<='9'){
			num=num*10+ch-'0';
		}else if (ch==','){
			insert(num);
			num=0;
		}else if (ch==EOF||ch=='\n'){
			break;
		}
	}
	int k;
	scanf("%d",&k);
	levelorder(k);
}
```

---


### 2.9 霍夫曼解码 {#tree-9}

<div class="problem-tag">练习题 · 树</div>

**题目描述**

设用于通信的电文由 a 到 h 共 8 个字母组成，字母在电文中出现的频率为 7，19，2，6，32，3，21，10。

根据这些频率作为权值构造哈夫曼树。用这棵哈夫曼树，将一串 0 和 1 组成的字符串，解码为其对应的字符。

**输入格式**

一个字符串（长度不超过 100），全部由 0 和 1 构成。并且这些编码都是符合哈夫曼树编码规则的，不会出现错误的编码格式。

**输出格式**

一个字符串，由 a 到 h 的字母组成，是输入的 01 字符串的解码内容。

**输入样例**

```text
10111010100001000110011110110100
```

**输出样例**

```text
hacfdehgb
```

**思路分析**

动手画出哈夫曼树，手算出哈夫曼编码表，如下表

| 字母 | 权值 | 哈夫曼编码 |
| --- | --- | --- |
| a | 7 | `1010` |
| b | 19 | `00` |
| c | 2 | `10000` |
| d | 6 | `1001` |
| e | 32 | `11` |
| f | 3 | `10001` |
| g | 21 | `01` |
| h | 10 | `1011` |

依次读入输入字符串的每一位，和哈夫曼编码表作比较

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#include <string.h>
int main(){
	char str[1000];
	scanf("%s",str);
	char s[10][1000];
	strcpy(s[0],"1010");
	strcpy(s[1],"00");
	strcpy(s[2],"10000");
	strcpy(s[3],"1001");
	strcpy(s[4],"11");
	strcpy(s[5],"10001");
	strcpy(s[6],"01");
	strcpy(s[7],"1011");
	char tmp[100];
	int p=0;
	int i,j;
	for (i=0;str[i]!='\0';i++){
		tmp[p]=str[i];
		tmp[p+1]='\0';
		p++;
		for (j=0;j<=7;j++){
			if (strcmp(tmp,s[j])==0){
				printf("%c",'a'+j);
				p=0;
			}
		}
	}
}
```

---


## 03 · 图 {#graph}

<span class="chapter-pill">GRAPHS</span>

### 3.1 拓扑排序 {#graph-1}

<div class="problem-tag">练习题 · 图</div>

**题目描述**

有如下图形，如果我们任意删除掉其中的某一条边，可能会使得拓扑序列发生变化。请给出删除某一条边之后的拓扑排序。

起始点是 S，终止点是 T。请使用邻接矩阵，并使用队列的方式管理入度为 0 的顶点。

![拓扑排序有向图](./images/topological-sort.png)

**输入格式**

一行，2 个字母，中间用逗号隔开。前一个字母表示将要删除的边的起始点，后一个字母表示将要删除的边的终止点。不考虑输入错误的情况。

**输出格式**

一行，字母构成的序列，中间由逗号隔开，表示拓扑排序的顺序。

**输入样例**

```text
A,B
```

**输出样例**

```text
S,B,G,D,H,A,E,I,F,C,T,
```

**思路分析**

只能手动将图用邻接矩阵存好，本质就是拓扑排序

开一个数组`din`记录每个点的入度

然后手写一个队列，加入入度为`0`的点

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	int g[15][15]={0};
	g[0][1]=1;g[0][4]=1;g[0][7]=1;
	g[1][2]=1;g[1][5]=1;
	g[2][3]=1;
	g[3][10]=1;
	g[4][1]=1;g[4][5]=1;
	g[5][3]=1;g[5][6]=1;g[5][9]=1;
	g[6][3]=1;g[6][10]=1;
	g[7][4]=1;g[7][5]=1;g[7][8]=1;
	g[8][5]=1;g[8][9]=1;
	g[9][6]=1;g[9][10]=1;
	char c1,c2;
	c1=getchar();
	getchar();
	c2=getchar();
	g[c1-'A'+1][c2-'A'+1]=0;
	int din[15]={0};
	int i,j;
	for (i=0;i<=10;i++){
		for (j=0;j<=10;j++){
			if (g[i][j]==1){
				din[j]++;
			}
		}
	}
	int q[100]={0};
	int rear=-1,front=0;
	for (i=0;i<=10;i++){
		if (din[i]==0){
			q[++rear]=i;
		}
	}
	while (rear>=front){
		int u=q[front++];
		if (u==0){
			printf("S,");
		}else if (u==10){
			printf("T,");
		}else {
			printf("%c,",'A'+u-1);
		}
		for (i=0;i<=10;i++){
			if (g[u][i]==1){
				din[i]--;
				if (din[i]==0){
					q[++rear]=i;
				}
			}
		}
	}
}
```

---


### 3.2 Shortest Path（最短路径） {#graph-2}

<div class="problem-tag">练习题 · 图</div>

**题目描述**

对于以下图形，求任意给定的 2 个顶点之间的最短路径。

![最短路径有向带权图](./images/shortest-path.png)

**输入格式**

一行，2 个不同的数字（1 至 7 之间，包含 1 和 7），用逗号隔开。前面一个数字表示起始顶点，后面一个数字表示结束顶点。

输入结尾没有逗号。

**输出格式**

一行，数字构成的序列，中间用逗号隔开，表示从起点到终点的最短路径。

如果不存在最短路径，输出 `-1`。

如果输出的是数字序列，结尾有逗号；如果输出 `-1`，结尾没有逗号。

**输入样例 1**

```text
1,7
```

**输出样例 1**

```text
1,4,7,
```

**输入样例 2**

```text
7,1
```

**输出样例 2**

```text
-1
```

**思路分析**

还是手动输入图，注意别写错了

用`dijkstra`算法，开一个`pre`数组存前驱，方便最后输出路径

注意小细节，如果找不到`v`要break

注意判断不可到达的方式`dist[b]==inf`

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#define inf 0x3f3f3f3f
int main(){
	int g[10][10]={0};
	int dist[10]={0};
	int i,j;
	for (i=1;i<=7;i++){
		dist[i]=inf;
	}
	g[1][2]=2;g[1][4]=1;
	g[2][4]=3;g[2][5]=10;
	g[3][1]=4;g[3][6]=5;
	g[4][3]=2;g[4][5]=2;g[4][6]=8;g[4][7]=4;
	g[5][7]=6;
	g[7][6]=1;
	int vis[10]={0};
	int a,b;
	scanf("%d,%d",&a,&b);
	dist[a]=0;
	int pre[10]={0};
	pre[a]=-1;
	for (i=1;i<=7;i++){
		int v=0;
		for (j=1;j<=7;j++){
			if (vis[j]==0){
				if (v==0){
					if (dist[j]!=inf){
						v=j;
					}
				}else {
					if (dist[j]<dist[v]){
						v=j;
					}
				}
			}
		}
		if (v==0){
			break;
		}
		vis[v]=1;
		for (j=1;j<=7;j++){
			if (g[v][j]!=0&&vis[j]==0){
				if (dist[j]>dist[v]+g[v][j]){
					dist[j]=dist[v]+g[v][j];
					pre[j]=v;
				}
			}
		}
	}
	if (dist[b]==inf){
		printf("-1");
		return 0;
	}
	int out[10];
	int cnt=0;
	while (1){
		out[cnt++]=b;
		b=pre[b];
		if (b==-1){
			break;
		}
	}
	for (i=cnt-1;i>=0;i--){
		printf("%d,",out[i]);
	}
}
```

---


### 3.3 朋友圈点赞 {#graph-3}

<div class="problem-tag">练习题 · 图</div>

**题目描述**

模拟微信朋友圈点赞的场景，要求用十字链表的方式进行数据结构的设计。

共有 5 个人，序号分别是 0 到 4。他们之间有不同的关注关系，这个关系由输入的序列来决定。

每个人都发表了一个朋友圈的短语，关注他的人进行点赞或不点赞。

点赞的规则为：每个人对其关注的朋友按照序号进行排序，只对其关注的朋友中的顺序为奇数的朋友点赞，对偶数的朋友不点赞。

要求计算某个人被点赞的情况。

**输入格式**

2 行。

第 1 行为一个数字构成的序列，数字间用逗号隔开，并以逗号结尾。每两个数字为一组，前面的数字代表的这个人能够看到后面那个数字代表的人的朋友圈。

第 2 行为要统计的被点赞的那个人的序号。

**输出格式**

1 行，列出点赞的那些朋友的序号。

如果只有一个赞，显示该朋友的序号加逗号结尾。

如果有多个，应从小到大排序，中间用逗号隔开，并以逗号结尾。

如果没有人点赞，则显示 `-1`。

**输入样例**

```text
0,1,0,2,0,3,1,4,2,1,2,3,3,2,4,0,4,1,4,3,
2
```

**输出样例**

```text
3,
```

**思路分析**

不用用十字链表，直接用邻接矩阵就行

当成有向图，考虑入度出度就行

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	int a[5][5]={0};
	while (1){
		char b,c;
		b=getchar();
		if (b=='\n'||b==EOF){
			break;
		}
		getchar();
		c=getchar();
		getchar();
		a[b-'0'][c-'0']=1;
	}
	int flag[5][5]={0};
	int i,j;
	for (i=0;i<5;i++){
		int cnt=0;
		for (j=0;j<5;j++){
			if (a[i][j]==1){
				cnt++;
				if (cnt%2==1){
					flag[i][j]=1;
				}
			}
		}
	}
	int k;
	scanf("%d",&k);
	int yes=0;
	for (i=0;i<5;i++){
		if (flag[i][k]==1){
			yes++;
			printf("%d,",i);
		}
	}
	if (yes==0){
		printf("-1");
	}
}
```

---

## 04 · 排序 {#sort}

<span class="chapter-pill">SORTING</span>


### 4.1 Insertion Sort {#sort-1}

<div class="problem-tag">练习题 · 排序</div>

**题目描述**

Implement the insertion sort algorithm in increasing order.

**输入格式**

2 lines.

The first line means the number of keys (≤20).

The second line gives the initial key sequence consisting of several integers separated by commas.

**输出格式**

Several lines.

Each line gives the result of every iteration of insertion sort. Add `\n` to the end of each line.

**输入样例**

```text
3
7,3,1,
```

**输出样例**

```text
3,7,1,
1,3,7,
```

**思路分析**

标准的插入排序

选一个数，依次跟前面的数比大小，若小，前面的数后移；若大，插入

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	int n;
	scanf("%d",&n);
	int a[100]={0};
	int i,j;
	for (i=0;i<n;i++){
		scanf("%d",&a[i]);
		getchar();
	}
	for (i=1;i<n;i++){
		int tmp=a[i];
		for (j=i-1;j>=0;j--){
			if (tmp<a[j]){
				a[j+1]=a[j];
				if (j==0){
					a[j]=tmp;
				}
			}else {
				a[j+1]=tmp;
				break;
			}
		}
		for (j=0;j<n;j++){
			printf("%d,",a[j]);
		}
		printf("\n");
	}
}
```

---


### 4.2 Shell Sort {#sort-2}

<div class="problem-tag">练习题 · 排序</div>

**题目描述**

Use Shell sort algorithm and Shell Increment Sequence to sort a sequence in descending orders.

**输入格式**

2 lines.

The first line means the number (≤20) of keys.

The second line consists of several integers separated by commas.

**输出格式**

Several lines.

Each line shows the middle result of Shell sort. Add `\n` to the end of each line.

**输入样例**

```text
10
49,38,65,97,76,13,27,50,2,8,
```

**输出样例**

```text
49,38,65,97,76,13,27,50,2,8,
76,97,65,50,49,38,27,13,2,8,
97,76,65,50,49,38,27,13,8,2,
```

**思路分析**

标准的希尔排序

按希尔增量序列，每一轮是一次插入排序

要三重循环

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	int n,a[100];
	scanf("%d",&n);
	int i,j;
	for (i=0;i<n;i++){
		scanf("%d",&a[i]);
		getchar();
	}

	int gap;
	for (gap=n/2;gap>0;gap=gap/2){
		for (i=gap;i<n;i++){
			int tmp=a[i];
			for (j=i;j>=gap;j-=gap){
				if (tmp>a[j-gap]){
					a[j]=a[j-gap];
					if (j-gap>=0&&j-gap<gap){
						a[j-gap]=tmp;
					}
				}else {
					a[j]=tmp;
					break;
				}
			}
		}
		for (i = 0;i < n;i++){
			printf("%d,",a[i]);
		}
		printf("\n");
	}
}
```

---


### 4.3 Selection Sort {#sort-3}

<div class="problem-tag">练习题 · 排序</div>

**题目描述**

Use selection sort algorithm to sort a sequence in ascending orders.

**输入格式**

2 lines.

The first line means the number (≤20) of keys.

The second line consists of several integers separated by commas.

**输出格式**

Several lines. Each line shows the step result of selection sort.

Add `\n` to the end of each line.

**输入样例**

```text
5
49,38,65,97,76,
```

**输出样例**

```text
38,49,65,97,76,
38,49,65,97,76,
38,49,65,76,97,
```

**思路分析**

标准的选择排序

每轮找最小的，交换到前面

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
#define INF 0x3f3f3f3f
int main(){
	int n,a[100];
	scanf("%d",&n);
	int i,j;
	for (i=0;i<n;i++){
		scanf("%d",&a[i]);
		getchar();
	}
	for (i=0;i<n-1;i++){
		int min=INF,index=-1;
		for (j=i;j<n;j++){
			if (a[j]<min){
				min=a[j];
				index=j;
			}
		}
		int tmp=a[i];
		a[i]=a[index];
		a[index]=tmp;
		for (j=0;j<n;j++){
			printf("%d,",a[j]);
		}
		printf("\n");
	}
}
```

---


### 4.4 Quick Sort {#sort-4}

<div class="problem-tag">练习题 · 排序</div>

**题目描述**

According to the basic idea of quick sort algorithm described in class, we will modify a little bit of this algorithm.

Only the first pivot is given by the input operation. The other pivots will still use Median-of-Three partitioning method.

The initial sequence is `{49,38,65,97,76,13,27,50,2,8}`. We will sort this sequence in ascending order.

The parameter Cutoff is 3.

**输入格式**

The index of first pivot in the sequence. The index begins from 0.

**输出格式**

Several lines. Each line shows the temporary result of sort.

In each iteration, if the quicksort method is used, then add `Qsort:` before the result. The first number in brackets is the left index of sequence processed by quick sort method, and the second number is the right index of this sequence.

If the insertion sort method is used, then add `Insert:` before the result. The first number in brackets is the left index of sequence processed by insertion sort method, and the second number means the amount of the following elements.

Add `\n` to the end of each line.

**输入样例**

```text
1
```

**输出样例**

```text
Qsort(0,9):2,8,27,13,38,97,65,50,49,76,
Qsort(0,3):2,8,27,13,38,97,65,50,49,76,
insert(0,1):2,8,27,13,38,97,65,50,49,76,
insert(2,2):2,8,13,27,38,97,65,50,49,76,
Qsort(5,9):2,8,13,27,38,50,65,49,76,97,
insert(5,3):2,8,13,27,38,49,50,65,76,97,
insert(9,1):2,8,13,27,38,49,50,65,76,97,
```

**思路分析**

快速排序+插入排序

快速排序选定pivot之后，将他交换到最右侧，不参与快速排序

记住快排的核心，左右双指针

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int a[10]={49,38,65,97,76,13,27,50,2,8};

void swap(int i,int j){
	int t=a[i];
	a[i]=a[j];
	a[j]=t;
}

void insertsort(int left,int right){
	int i,j;
	for (i=left+1;i<=right;i++){
		int tmp=a[i];
		for (j=i;j>left&&a[j-1]>tmp;j--){
			a[j]=a[j-1];
		}
		a[j]=tmp;
	}
	printf("insert(%d,%d):",left,right-left+1);
	for (i=0;i<10;i++){
		printf("%d,",a[i]);
	}
	printf("\n");
}

int median3(int left,int right){
	int center=(left+right)/2;
	if (a[left]>a[center]){
		swap(left,center);
	}
	if (a[left]>a[right]){
		swap(left,right);
	}
	if (a[center]>a[right]){
		swap(center,right);
	}
	swap(center,right-1);
	return right-1; 
}

void quicksort(int left,int right,int firstpivot){
	if (right-left+1<=3){
		insertsort(left,right);
		return;
	}
	int pos,i,j;
	if (firstpivot>=0){
		swap(firstpivot,right);
		pos=right;
		i=left,j=right-1;
	}else {
		pos=median3(left,right);
		i=left+1,j=pos-1;
	}
	while(1){
		while (i<=pos-1&&a[i]<a[pos]){
			i++;
		}
		while (j>=left&&a[j]>a[pos]){
			j--;
		}
		if (i>=j){
			break;
		}
		swap(i,j);
		i++;j--;
	}
	swap(i,pos);
	printf("Qsort(%d,%d):",left,right);
	for (j=0;j<10;j++){
		printf("%d,",a[j]);
	}
	printf("\n");
	quicksort(left,i-1,-1);
	quicksort(i+1,right,-1);
}

int main(){
	int n;
	scanf("%d",&n);
	quicksort(0,9,n);
}
```

---


### 4.5 Radix Sort {#sort-5}

<div class="problem-tag">练习题 · 排序</div>

**题目描述**

Given a sequence of numbers separated by comma, you should sort them by radix sort.

Output the step result of each pass.

**输入格式**

2 lines.

The first line is a sequence of numbers (≤20) separated by comma.

The second line is the step pass number (<5).

**输出格式**

1 line.

The sequence of the specified pass separated by comma.

**输入样例**

```text
5,2,21,
1
```

**输出样例**

```text
21,2,5,
```

**思路分析**

基数排序（Radix Sort）是一种非比较排序算法。本题采用最低位优先（LSD）基数排序，从个位开始，依次按照十位、百位、千位进行排序。

1. **确定排序趟数**：寻找序列中的最大值，根据最大值的位数确定基数排序需要进行的趟数。
2. **提取数字**：使用 `(a[i]/exp)%10` 获取当前元素对应数位上的数字，其中 `exp` 依次取 1、10、100、1000 等。
3. **分配（Distribution）**：设置 10 个桶，根据当前数位上的数字，将元素按照原有顺序放入对应的桶中。
4. **收集（Collection）**：按照桶编号从 0 到 9 的顺序，将各桶中的元素依次取出，重新存入原数组。
5. **输出结果**：每完成一次分配与收集，排序趟数加 1，当达到指定趟数 `t` 时，输出当前序列，并在下一趟开始前清空各桶的计数。

其中，`count[i]` 用于记录第 i 个桶中元素的数量。

- 时间复杂度：O(d(N+R))
- 空间复杂度：当前二维桶实现为 O(RN)；常规计数分配实现为 O(N+R)
- 稳定性：稳定排序
- d 为最大元素的位数，R 为基数，本题中 R=10。

**题解代码（C语言）**

```c:line-numbers
#include <stdio.h>
int main(){
	int n=0,a[1000];
	int i,j;
	char ch;
	int num=0;
	int max=-1;
	while (1){
		ch=getchar();
		if (ch>='0'&&ch<='9'){
			num=num*10+ch-'0';
		}else if (ch==','){
			a[n++]=num;
			if (num>max){
				max=num;
			}
			num=0;
		}else if (ch==EOF||ch=='\n'){
			break;
		}
	}
	int t;
	scanf("%d",&t);
	int bucket[10][1000];
	int count[10]={0};
	int exp=1;
	int cnt=0;
	for (exp=1;max/exp>0;exp*=10){
		for (i=0;i<n;i++){
			int digit=(a[i]/exp)%10;
			bucket[digit][count[digit]++]=a[i];
		}
		int k=0;
		for (i=0;i<=9;i++){
			for (j=0;j<count[i];j++){
				a[k++]=bucket[i][j];
			}
		}
		cnt++;
		if (cnt==t){
			for (i=0;i<n;i++){
				printf("%d,",a[i]);
			}
			printf("\n");
		}
		for (i=0;i<=9;i++){
			count[i]=0;
		}
	}
}
```

---

## 05 · 散列 {#hash}

<span class="chapter-pill">HASHING</span>

### 5.1 How to Place the Mail {#hash-1}

<div class="problem-tag">练习题 · 散列 · 平方探测</div>

**题目描述**

Given 10 boxes, numbered from 0 to 9, to store mail items. Every item is also signed with a phone number of its receiver. Try to match the box number with the last digit of the related phone number. If the box has already been occupied, use the quadratic probing method to deal with the collision.

**输入格式**

A series of phone numbers separated by commas.

**输出格式**

Output the phone numbers of the items in boxes 0 to 9. If a box is empty, output 0.

**输入样例**

```text
13801014370,13901021320,13621026170
```

**输出样例**

```text
13801014370,13901021320,0,0,13621026170,0,0,0,0,0
```

**思路分析**

散列+平方探测，思路比较简单

注意，电话号码不一定是11位，要用`strlen`取最后一位，平方探测后要模10

**题解代码（C语言）**

```c
#include <stdio.h>
#include <string.h>
int main(){
	char box[10][20];
	int vis[10]={0};
	char a[10][20];
	char s[2000];
	scanf("%s",s);
	int i,p=0,cnt=0;
	for (i=0;s[i]!='\0';i++){
		if (s[i]>='0'&&s[i]<='9'){
			a[cnt][p++]=s[i];
		}else if (s[i]==','){
			a[cnt][p]='\0';
			cnt++;
			p=0;
		}
	}
	a[cnt][p]='\0';
	cnt++;
	for (i=0;i<cnt;i++){
		if (vis[a[i][strlen(a[i])-1]-'0']==0){
			strcpy(box[a[i][strlen(a[i])-1]-'0'],a[i]);
			vis[a[i][strlen(a[i])-1]-'0']=1;
		}else {
			int q=a[i][strlen(a[i])-1]-'0';
			int j;
			for (j=1;j<10;j++){
				int k=(q+j*j)%10;
				if (vis[k]==0){
					strcpy(box[k],a[i]);
					vis[k]=1;
					break;
				}
			}
		}
	}
	for (i=0;i<10;i++){
		if (vis[i]==0){
			printf("0");
		}else {
			printf("%s",box[i]);
		}
		if (i!=9){
			printf(",");
		}
	}
	printf("\n");
}
```

---

## 06 · KMP {#kmp}

<span class="chapter-pill">STRING MATCHING</span>

### 6.1 字符串首次匹配 {#kmp-1}

<div class="problem-tag">练习题 · KMP</div>

**题目描述**

给定文本串 `S` 和模式串 `P`，输出 `P` 在 `S` 中第一次出现的位置（从 0 开始）。

**输入格式**

第一行输入 `S`，第二行输入 `P`，均不含空格。

**输出格式**

输出首次匹配位置；若不存在输出 `-1`。

**输入样例**

```text
ababcabc
abc
```

**输出样例**

```text
2
```

---

### 6.2 字符串匹配次数 {#kmp-2}

<div class="problem-tag">练习题 · KMP</div>

**题目描述**

给定文本串 `S` 和模式串 `P`，统计 `P` 在 `S` 中出现的次数，允许重叠。

**输入格式**

第一行输入 `S`，第二行输入 `P`，均不含空格。

**输出格式**

输出匹配次数。

**输入样例**

```text
aaaaa
aa
```

**输出样例**

```text
4
```

---

