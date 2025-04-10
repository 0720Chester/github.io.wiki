**3.数论**
* 欧拉筛
```
#include <iostream>
#include <cstring>
#include <vector>

using namespace std;
const int N=100000010;
bool judge[N];
vector<int> v;
int n;
void isprime(int n) {
    memset(judge, true, sizeof(judge));
    judge[0]=false;
    judge[1]=false;
    for(int i=2;i<=n;i++) {
        if(judge[i]) {v.push_back(i);}
        for (int j=0;j<v.size();j++) {
            if (i*v[j]>n) break;
            judge[i*v[j]]=false;
            if (i%v[j]==0) break;
        }
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    int q;
    cin>>n>>q;
    isprime(n);    
    while(q--) {
        int x;
        cin >> x;
        cout<<v[x-1]<<endl;
    }
    return 0;
}
```
* 快速幂
```
#include <iostream>
using namespace std;
long long fastPower(long long a,long long b,long long p){
if(b==0) return 1;
long long res=fastPower(a,b/2,p);
res=res*res%p;
if(b%2==0) return res;
res=res*a%p;
return res;
}
int main() {
long long a,b,p;
cin>>a>>b>>p;
long long ans=fastPower(a,b,p);
cout<<a<<"^"<<b<<" mod"<<" "<<p<<"="<<ans;
return 0;
}
```