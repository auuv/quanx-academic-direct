# 高校科研资源直连规则

本规则根据山东大学图书馆数据库导航列出的资源入口整理，将重复的平台域名合并为 Quantumult X `host-suffix` 规则，并按域名字母顺序排列。中文数据库站点和中国境内镜像不单独列出，依赖现有的 `geoip, cn, direct` 规则。规则命中只决定网络走 `direct`，不提供账号、授权或全文访问权限。

## 添加到 Quantumult X

在 GitHub 仓库中打开 `academic-direct.list`，使用 Raw 视图作为远程规则来源，并添加到配置文件的 `[filter_remote]` 区域。若已有该区域，只添加规则项，不要重复添加区域标题。

## 网络访问说明

`direct` 表示由当前网络出口直接访问。校外访问若需要学校 VPN、图书馆代理或 CARSI，请按学校提供的方式连接；是否能访问全文仍由学校订阅和出版平台授权决定。规则采用 Quantumult X 的 `host-suffix, 域名, direct` 格式。
