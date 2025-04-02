# _**警告 vector记得resize**_

# 输入与输出
1.快速读入
```
int read() {
    int x=0,w=1;
    char ch=0;
    while (ch<'0'||ch>'9') {
        if (ch=='-') w=-1;
        ch=getchar();
    }
    while (ch>='0'&&ch<='9') {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*w;
}
```
2.关流
```
ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
```
# **模板**
**1.数据结构**
* 单向链表
![image](https://github.com/user-attachments/assets/526aa0ee-478a-4acf-b550-3d6a7707ca9e)
```
#include <iostream>
#include <cstring>
using namespace std;

typedef struct node {
    int next;
    int val;
}node;
const int N=1000010;
node arr[N];

int main() {
ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    memset(arr,0,sizeof(node)*N);
    arr[0].val=1;
    arr[0].next=-1;
    int q;
    cin >> q;
    while(q--) {
        char op;
        cin >> op;
        if(op=='1') {
            int x,y;
            cin >> x >> y;
            arr[y].val=y;
            arr[y].next=arr[x].next;
            arr[x].next=y;
        }
        else if(op=='2') {
            int x;
            cin >> x;
            if(arr[x].next==-1) {cout<<0<<endl;}
            else cout<<arr[x].next<<endl;
        }
        else if(op=='3') {
            int x;
            cin >> x;
            if (arr[x].next != -1) {
                int temp = arr[x].next;
                if (arr[temp].next != -1) {  
                    arr[x].next = arr[temp].next;
                } else {
                    arr[x].next = -1;  
                }
            }
        }
    }
    return 0;
}
```
* 树的遍历
![image](https://github.com/user-attachments/assets/c0707c69-a128-4a15-96f1-6b01c0f2ab30)
```
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

typedef struct tree {
    int left;
    int right;
    int fatherNode;
}tree;
vector<tree> trees(100010);
void _front(int x) {
    if (x==0) return;
    cout << x << " ";
    if (trees[x].left != 0) {
        _front(trees[x].left);
    }
    if (trees[x].right != 0) {
        _front(trees[x].right);
    }
}
void _medium(int x) {
    if (x==0) return;
    if (trees[x].left != 0) {
        _medium(trees[x].left);
    }
    cout<< x<<" ";
    if (trees[x].right != 0) {
        _medium(trees[x].right);
    }
}
void _back(int x) {
    if (x==0) return;
    if (trees[x].left != 0) {
        _back(trees[x].left);
    }
    if (trees[x].right != 0) {
        _back(trees[x].right);
    }
    cout<< x<<" ";
}

int main() {
int n;
    cin >> n;
    int root=1;
    for (int i=1;i<=n;i++) {
        int x,y;
        cin >> x >> y;
        if (i==1) {trees[root].left=x; trees[root].right=y;}
        else {trees[i].left=x; trees[i].right=y;}
    }
    _front(root);
    cout << endl;
    _medium(root);
    cout << endl;
    _back(root);
    return 0;
}
```