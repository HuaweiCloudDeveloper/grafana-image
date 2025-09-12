 <h1 align="center">Grafana数据可视化和监控平台</h1>
  <p align="center">
    <a href="README.md"><strong>English</strong></a> | <strong>简体中文</strong>
  </p>


## 目录

- [仓库简介](#项目介绍)
- [前置条件](#前置条件)
- [镜像说明](#镜像说明)
- [获取帮助](#获取帮助)
- [如何贡献](#如何贡献)

## 项目介绍

[Grafana](https://github.com/grafana/grafana) Grafana 是一款开源、跨平台、高度可扩展的数据可视化与监控分析工具，旨在帮助用户将分散的数据源转化为直观、可交互的仪表盘（Dashboard），实现数据的实时监控、趋势分析与问题定位。本商品基于鲲鹏服务器的Huawei Cloud EulerOS 2.0 64bit系统，提供开箱即用的Grafana。

## 核心特性

- **‌多数据源整合‌：** 无需将数据导入第三方数据库，可直接对接Kubernetes、云服务、日志系统等不同数据源，实现单一面板可视化。
- **‌实时监控与可视化‌：** 支持创建动态仪表板，实时展示系统性能指标、业务关键指标（KPIs）及日志数据，支持图表、图形、仪表盘等多种类型。
- **‌协作与共享‌：** 允许团队成员共同创建和编辑仪表板，促进数据洞察的共享与协作。

本项目提供的开源镜像商品 [**Grafana数据可视化和监控平台**]() 已预先安装12.1.0版本的Grafana及其相关运行环境，并提供部署模板。快来参照使用指南，轻松开启“开箱即用”的高效体验吧。


> **系统要求如下：**
> - CPU: 2vCPUs 或更高
> - RAM: 4GB 或更大
> - Disk: 至少 40GB

## 前置条件
[注册华为账号并开通华为云](https://support.huaweicloud.com/usermanual-account/account_id_001.html)

## 镜像说明

| 镜像规格                                                                                                    | 特性说明 | 备注 |
|---------------------------------------------------------------------------------------------------------| --- | --- |
| [Grafana-12.1.0-kunpeng](https://github.com/Francolinuszhegu/grafana-image/tree/Grafana-12.1.0-kunpeng) | 基于鲲鹏服务器 + Huawei Cloud EulerOS 2.0 64bit 安装部署 |  |

## 获取帮助
- 更多问题可通过 [issue](https://github.com/HuaweiCloudDeveloper/grafana-image/issues) 或 华为云云商店指定商品的服务支持 与我们取得联系
- 其他开源镜像可看 [open-source-image-repos](https://github.com/HuaweiCloudDeveloper/open-source-image-repos)

## 如何贡献
- Fork 此存储库并提交合并请求
- 基于您的开源镜像信息同步更新 README.md