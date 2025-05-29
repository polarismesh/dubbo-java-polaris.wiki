# dubbo-java-polaris

## 介绍

`dubbo-java-polaris` 是腾讯开源的基于 [Apache Dubbo](https://github.com/apache/dubbo) 框架的扩展，便于使用dubbo框架开发的应用可以接入并使用北极星的各部分功能。

`dubbo-java-polaris` 的核心依托腾讯开源的一站式服务发现与治理平台 [PolarisMesh](https://polarismesh.cn/)，实现各种分布式微服务场景。

- [北极星 Github 主页](https://github.com/polarismesh/polaris)
- [北极星主页](https://polarismesh.cn/)

## 体验环境

- 管控台地址： http://119.91.66.223/
    - 账号：polaris
    - 密码：polaris
- 控制面地址： `grpc://119.91.66.223:8091`
- `dubbo-examples` 下 example 地址都默认指向了体验服务地址（`grpc://119.91.66.223:8091`），如果您只是体验 `dubbo-java-polaris`，可直接一键运行任何 example。
