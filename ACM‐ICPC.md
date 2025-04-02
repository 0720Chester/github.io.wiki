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
