**4.字符串**
* KMP
```
#include <iostream>
#include <vector>
#include <string>
using namespace std;
vector<int> build(const string &s2) {    
int n=s2.size();    
vector<int> nxt(n, 0);    
for (int i=1,k=0;i<n;++i) {        
while (k>0&&s2[i]!=s2[k]) k=nxt[k-1];        
if (s2[i]==s2[k]) ++k;        
nxt[i]=k;    
}    
return nxt;
}
vector<int> KMP(const string &s1, const string &s2) {    
int m=s1.size(), n=s2.size();    
vector<int> nx=build(s2),res;    
for (int i=0,j=0;i<m;++i) {        
while (j>0&&s1[i]!=s2[j]) j=nx[j-1];        
if (s1[i]==s2[j]) ++j;        
if (j==n) {            
res.push_back(i-n+1);            
j=nx[j-1];        
}    
}    
return res;
}
int main() {    
string s1,s2;    
cin>>s1>>s2;    
vector<int> res =KMP(s1,s2);    
for (int i=0;i<res.size();++i) {        
cout<<res[i]+1<<endl;    
}    
vector<int> nx=build(s2);    
for (int i=0;i<nx.size();++i) {        
if (i > 0) cout << ' ';        
cout << nx[i];    
}    
cout << '\n';    
return 0;
}
```