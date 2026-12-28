# Quantumult X Mac 配置：AI 与学术资源

这是一个精简的 Quantumult X 配置模板，面向 MacBook 使用：

- 常见 AI 服务域名明确走 `Final`。
- 中国 IP 由 `geoip, cn, direct` 直连。
- ScienceDirect、Taylor & Francis 等指定学术平台及相关域名直连，其余未命中的网站由 `final, Final` 交给代理策略。
- 局域网和私有地址直连。

## 首次使用

1. 在 Quantumult X for Mac 中导入 `quanx-mac.conf`。
2. 在本机的 `[server_remote]` 中添加自己的节点订阅，或在应用中导入节点。不要把含有个人令牌的订阅地址提交到公开仓库。
3. 配置中的 `Final` 策略组会收集已导入的节点；在应用里选定要使用的节点。

学术数据库的全文访问仍受学校订阅授权、校外访问方式和出版平台限制；规则只负责选择网络出口。

## 旧订阅兼容

`academic-direct.list` 已恢复，供原有订阅继续使用。该列表会让所列学术平台直连。新版 `quanx-mac.conf` 已包含选定平台的直连规则。额外启用旧列表会让更多学术平台直连。
