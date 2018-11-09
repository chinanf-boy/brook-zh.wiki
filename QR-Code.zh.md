
QR数据Formart:

```
brook://urlencode(MODE SERVER PASSWORD)
```

> urlencode()是一个虚拟的RFC3986函数,意味着在括号中编码字符串

模式:`default`要么`stream`

例

-   模式:`default`
-   服务器:`1.2.3.4:5`
-   密码:`password`

QR数据是:`brook://default%3A1.2.3.4%3A5%20password`
