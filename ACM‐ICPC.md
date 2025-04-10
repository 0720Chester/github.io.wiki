# _**警告 vector记得resize**_
# _**警告 记得开long long**_
# _**a,b=map(int,input().split())**_
# _**import sys   sys.set_int_max_str_digits(1000000)   Python中高精度处理**_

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
* 线段树
![image](https://github.com/user-attachments/assets/be6f90e5-b71e-4f1e-bbee-9d55b0d7ead3)

```
#include <iostream>

using namespace std;

const long long N=100010;
long long d[N*4];
long long arr[N];
long long tag[N*4];
void build(long long left,long long right,long long root) {
    if(left==right) {
        d[root]=arr[left];
    } else {
        long long mid=(left+right)/2;
        build(left,mid,root*2);
        build(mid+1,right,root*2+1);
        d[root]=d[root*2]+d[root*2+1];
    }
}
long long getSum(long long l,long long r,long long left,long long right,long long root) {
    if (l<=left && right<=r) return d[root];
    long long mid=left+(right-left)/2;
    long long sum=0;
    if (tag[root] && left!=right) {
        d[root*2] += tag[root]*(mid-left+1);
        d[root*2+1] += tag[root]*(right-mid);
        tag[root*2] += tag[root];
        tag[root*2+1] += tag[root];
        tag[root] = 0;
    }
    if (l <= mid) sum += getSum(l, r, left, mid, root*2);
    if (r > mid) sum += getSum(l, r, mid+1, right, root*2+1);
    return sum;
}
void update(long long l,long long r,long long delta,long long left,long long right,long long root) {
    if(l<=left && right<=r) {
        d[root] += (right-left+1)*delta;
        tag[root] += delta;
        return;
    }
    long long mid=left+(right-left)/2;
    if (tag[root] && left!=right) {
        d[root*2] += tag[root]*(mid-left+1);
        d[root*2+1] += tag[root]*(right-mid);
        tag[root*2] += tag[root];
        tag[root*2+1] += tag[root];
        tag[root] = 0;
    }
    if (l <= mid) update(l, r, delta, left, mid, root*2);
    if (r > mid) update(l, r, delta, mid+1, right, root*2+1);
    d[root] = d[root*2] + d[root*2+1];
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    long long n, m;
    cin >> n >> m;
    for(long long i=1; i<=n; i++) {
        cin >> arr[i];
    }
    build(1, n, 1);
    while(m--) {
        long long op;
        cin >> op;
        if(op == 1) {
            long long x, y, k;
            cin >> x >> y >> k;
            update(x, y, k, 1, n, 1);
        } else if(op == 2) {
            long long x, y;
            cin >> x >> y;
            cout << getSum(x, y, 1, n, 1) << endl;
        }
    }
    return 0;
}
```
* 并查集
![image](https://github.com/user-attachments/assets/87a1dd1e-96a5-477e-b84a-3102b36c46d2)
```
#include <iostream>
#include <vector>
#include <map>

using namespace std;

const int N=5010;
int f[N];
int find(int x) {
    return x==f[x]?x:f[x]=find(f[x]);
}

int main() {
ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    int n,m,p;
    cin>>n>>m>>p;
    for(int i=1;i<=n;i++) f[i]=i;
    while(m--) {
        int x,y;
        cin>>x>>y;
        f[find(x)]=find(y);
    }
    while(p--) {
        int x,y;
        cin>>x>>y;
        if(find(y)==find(x)) cout<<"Yes"<<endl;
        else cout<<"No"<<endl;
    }
    return 0;
}
```
**2.图论**
* 拓扑排序
![image](https://github.com/user-attachments/assets/03e09dae-da70-44e3-968f-f824ac8f3443)
```
#include <vector>
#include <iostream>
#include <queue>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    int n;
    cin >> n;
    queue<int> q;
    vector<int> in(n + 1, 0);
    vector<vector<int> > adjacency(n + 1);
    for (int i = 1; i <= n; i++) {
        int x;
        while (cin >> x) {
            if (x == 0) break;
            adjacency[i].push_back(x);
            in[x]++;
        }
    }
    for (int i = 1; i <= n; i++) {
        if (!in[i]) {
            q.push(i);
        }
    }
    while (!q.empty()) {
        int p = q.front();
        q.pop();
        cout << p << " ";
        for (int i = 0; i < adjacency[p].size(); i++) {
            int u = adjacency[p][i];
            in[u]--;
            if (in[u] == 0) {
                q.push(u);
            }
        }
    }
    return 0;
}
```
* 最短路

（1）Dijkstra算法
```
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>

using namespace std;

int n, m, s;
typedef struct edge {
    int to;
    int weight;
} edge;
typedef struct node {
    int distance;
    int to;
    bool operator>(const node& x) const {
        return distance > x.distance;
    }
} node;
vector<vector<edge>> mp;
bool vis[100010];
int dis[100010];
priority_queue<node, vector<node>, greater<node>> q;
void dijkstra(int n, int s) {
    memset(vis, false, sizeof(vis));
    memset(dis, 0x3f, sizeof(dis));
    dis[s] = 0;
    q.push(node{0, s});
    while (!q.empty()) {
        int u = q.top().to;
        q.pop();
        if (vis[u]) continue;
        vis[u] = true;
        for (auto it : mp[u]) {
            int v = it.to;
            int w = it.weight;
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                q.push(node{dis[v], v});
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n >> m >> s;
    mp.resize(n + 1);
    for (int i = 0; i < m; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        mp[u].push_back(edge{v, w});
    }
    dijkstra(n, s);
    for (int i = 1; i <= n; i++) {
        cout << dis[i] << " ";
    }
    return 0;
}    
```
（2）SPFA算法
```
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>

using namespace std;

typedef struct edge {
    int to;
    int weight;
} edge;
int n, m;
vector<edge> mp[1510];
const int N = 1510;
bool vis[N];
int dis[N];
void SPFA(int x) {
    fill(dis + 1, dis + 1 + n, 0x7ffff);
    queue<int> q;
    vis[x] = true;
    q.push(x);
    dis[x] = 0;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        vis[u] = false;
        for (int i = 0; i < mp[u].size(); i++) {
            int v = mp[u][i].to;
            int w = mp[u][i].weight;
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                if (!vis[v]) {
                    q.push(v);
                    vis[v] = true;
                }
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n >> m;
    memset(vis, false, sizeof(vis));
    for (int i = 1; i <= m; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        mp[u].push_back({v, -w});
    }
    SPFA(1);
    if (dis[n] == 0x7ffff) {
        cout << "-1";
    } else {
        cout << -dis[n];
    }
    return 0;
}    
```