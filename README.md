# Quantumult X 高校科研资源直连规则

面向高校图书馆常见订阅资源的通用分流规则，覆盖中文学术数据库、引文索引平台、综合出版商，以及理工医和人文社科常用资源。每所学校实际购买的数据库不同；规则命中只决定网络走 `direct`，不提供账号、授权或全文访问权限。

## 添加到 Quantumult X

将下面几行加入配置文件的 `[filter_remote]` 区域。该公开地址可直接作为远程规则使用：

```ini
[filter_remote]
https://raw.githubusercontent.com/auuv/quanx-academic-direct/main/academic-direct.list, tag=Academic-Direct, force-policy=direct, update-interval=86400, enabled=true
```

如果已有 `[filter_remote]` 区域，只添加 URL 那一行，不要重复添加区域标题。也可以下载 `academic-direct.list` 后作为本地过滤规则导入。

## 网络访问说明

`direct` 表示由当前网络出口直接访问。若校外访问需要学校 VPN、图书馆代理或统一身份认证，请按学校提供的方式连接；是否能访问全文仍由学校订阅和出版平台授权决定。

本规则是通用起始清单，不针对某所高校的采购目录。可根据本校图书馆的数据库列表补充或删除域名。规则采用 Quantumult X 官方示例支持的 `host-suffix, 域名, direct` 格式.
