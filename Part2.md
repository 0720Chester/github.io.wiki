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