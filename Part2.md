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
* Floyd
![image](https://github.com/user-attachments/assets/b5fd53bb-4472-4d79-9eb7-f5022a35e0b3)
```
#include<bits/stdc++.h>
using namespace std;
const int maxn=100+10;
const int INF=0x3f3f3f3f;
struct Edge{
    int to,weight;
};
vector<Edge> graph[maxn];//邻接表存储图
int dist[maxn][maxn];//存储最短路径
void Floyd(int n){
    //初始化dist数组
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(i==j) dist[i][j]=0;
            else dist[i][j]=INF;
        }
    }
    //用邻接表重置dist数组
    for(int i=1;i<=n;i++){
        for(auto &edge:graph[i]){
            int j=edge.to;
            int w=edge.weight;
            dist[i][j]=min(dist[i][j],w);
            dist[j][i]=min(dist[j][i],w);
        }
    }
    //Floyd算法核心
    for(int k=1;k<=n;k++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                if(dist[i][k]!=INF&&dist[k][j]!=INF){
                    dist[i][j]=min(dist[i][j],dist[i][k]+dist[k][j]);
                }
            }
        }
    }
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        graph[u].push_back({v,w});
        graph[v].push_back({u,w});
    }
    Floyd(n);
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            cout<<dist[i][j]<<" ";
        }
        cout<<endl;
    }
    return 0;
}
```
* 最小生成树
![image](https://github.com/user-attachments/assets/080601dc-e6f0-4094-9d70-36928e1cf53a)
```
#include <iostream>
#include <vector>
#include <queue>
#include <cstring>

using namespace std;

const int N=5005;
int n,m;
typedef struct node{
    int distance;
    int to;
    bool operator>(const node& b) const
    {
        return distance > b.distance;
    }
}node;
typedef struct edge{
    int to;
    int weight;
}edge;
vector<vector<edge> > mp;
bool vis[N];
int dist[N];
priority_queue<node,vector<node>,greater<node> > q;
long long ans=0;
void prim(int n,int start) 
{
    memset(vis,false,sizeof(vis));
    fill(dist+1,dist+n+1,0x3f3f3f3f);
    dist[start]=0;
    int sum=0;
    q.push({0,start});
    while(!q.empty()) {
        int u=q.top().to;
        int d=q.top().distance;
        q.pop();
        if(vis[u]) continue;
        vis[u]=true;
        sum+=d;
        for(int i=0;i<mp[u].size();i++) {
            int v=mp[u][i].to;
            int w=mp[u][i].weight;
            if (!vis[v]&&w<dist[v]) {
                dist[v]=w;
                q.push({dist[v],v});
            }
        }
    }
    for (int i=1;i<=n;i++) {
        if (!vis[i]) {
        cout<<"orz"<<endl;
        return;
        }
    }
    cout<<sum<<endl;
}

int main() 
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin>>n>>m;
    mp.resize(n+1);
    for(int i=0;i<m;i++) {
        int u,v,w;
        cin>>u>>v>>w;
        mp[u].push_back(edge{v,w});
        mp[v].push_back(edge{u,w});
    }
    prim(n,1);
    return 0;
}
```