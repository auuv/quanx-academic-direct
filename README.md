# Quantumult X 高校科研资源直连规则

本规则依据[山东大学图书馆数据库导航](https://library.sdu.edu.cn/dataBank/digitalresource.html)列出的资源入口整理，将重复的平台域名合并为 Quantumult X `host-suffix` 规则。中文数据库站点和中国境内镜像不单独列出，依赖现有的 `geoip, cn, direct` 规则。规则命中只决定网络走 `direct`，不提供账号、授权或全文访问权限。

## 添加到 Quantumult X

将下面几行加入配置文件的 `[filter_remote]` 区域。该公开地址可直接作为远程规则使用：

```ini
[filter_remote]
https://raw.githubusercontent.com/auuv/quanx-academic-direct/main/academic-direct.list, tag=Academic-Direct, force-policy=direct, update-interval=86400, enabled=true
```

如果已有 `[filter_remote]` 区域，只添加 URL 那一行，不要重复添加区域标题。也可以下载 `academic-direct.list` 后作为本地过滤规则导入。

## 网络访问说明

`direct` 表示由当前网络出口直接访问。校外访问若需要学校 VPN、图书馆代理或 CARSI，请按学校提供的方式连接；是否能访问全文仍由学校订阅和出版平台授权决定。规则采用 Quantumult X 官方示例支持的 `host-suffix, 域名, direct` 格式。
