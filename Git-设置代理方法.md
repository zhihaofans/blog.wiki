### 设置方法：

socks5:
```
git config --global http.proxy 'socks5://127.0.0.1:1086'

git config --global https.proxy 'socks5://127.0.0.1:1086'
```

HTTP

```
git config --global http.proxy 'http://127.0.0.1:1080'

git config --global https.proxy 'http://127.0.0.1:1080'
```

### 取消方法：

```
git config --global --unset http.proxy

git config --global --unset https.proxy
```