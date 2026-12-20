简体中文 | [English](./README.md) | [Русский](./README-RU.md)

# BASE MQTT BROKER

> **基于 [EMQX](https://github.com/emqx/emqx) v5.8.9 的社区维护分支（Fork）。**

## 关于本项目

`BASE MQTT BROKER` 是开源 [EMQX](https://github.com/emqx/emqx) MQTT 消息服务器在 **5.8.9 版本**时的一个分支。

**为什么要创建这个分支：** EMQX 已不再是开源项目，新版本不再以开源许可证发布。本仓库从最后一个开源代码版本（5.8.9）继续演进，使社区始终能够获得一个自由、开放且持续维护的 MQTT 服务器。

**我们在这里做什么：**

- 在 EMQX 5.8.9 代码库的基础上继续开发，并以本分支独立的 1.x 版本号发布。
- 修复缺陷和问题。
- 跟踪、评估并修复安全漏洞。

**本分支不是什么：**

- 与 EMQ Technologies Co., Ltd. 或 EMQX 项目**没有**任何隶属、认可或赞助关系。“EMQX”是其各自所有者的商标，此处仅用于说明代码来源。
- **不会**持续同步上游：对于上游已不再开源的版本，我们不会合并其变更。

特别感谢 EMQX 的作者和贡献者，本项目建立在他们的工作之上。原始提交历史和版权声明均予以保留。

## 功能（继承自 EMQX 5.8.9）

- 可扩展的 MQTT 服务器，采用无主节点分布式架构，支持水平扩展。
- 支持 MQTT 3.1、3.1.1 和 5.0，传输层支持 TCP、TLS/SSL、WebSocket 和 QUIC，并提供 HTTP API。
- 内置基于 SQL 的规则引擎，可实时提取、过滤、丰富和转换物联网数据。
- 多种认证与授权机制。
- 运维友好：提供 Dashboard、REST API 和可观测性工具。

## 分支与版本

本分支的版本号**从 1.0.0 重新开始**，与 EMQX 的版本号无关（代码本身源自 EMQX 5.8.9）。

| 分支 | 用途 |
| ---- | ---- |
| `master` | 最新代码。 |
| `vx.y.z` | 已发布的代码，每个版本一个分支（例如 `v1.0.0`）。 |
| `original` | 未经修改的 EMQX 5.8.9 原始代码，作为参考基线。 |
| 其他分支 | 功能开发分支。 |

## 从源码构建

环境要求：Erlang/OTP 25 或 26（参见 [.tool-versions](./.tool-versions)），以及常用构建工具链（`make`、`git`、C 编译器等）。

```bash
git clone https://github.com/thebases/base-mqtt.git
cd base-mqtt
make
_build/emqx/rel/emqx/bin/emqx console
```

> 注意：为与 5.8.9 代码库保持兼容，内部应用名称、发布产物和配置项仍沿用 `emqx` 命名。

## 文档

本分支与 EMQX 5.8.x 差异不大，因此上游 5.8 文档大体仍然适用：[docs.emqx.com/zh/emqx/v5.8](https://docs.emqx.com/zh/emqx/v5.8/)。本分支中有差异的行为将在本仓库中说明。

## 参与贡献

欢迎提交 Issue 和 Pull Request。请参阅[贡献指南](./CONTRIBUTING.md)。

## 安全

如需报告安全漏洞，请参阅 [SECURITY.md](./SECURITY.md)。请勿通过公开 Issue 报告安全问题。

## 源码许可

详见 [LICENSE](./LICENSE)。本仓库的源码使用多种许可证：

- 默认：Apache License 2.0，参见 [APL.txt](./APL.txt)，适用于所有未包含其他许可证文件的目录。
- `apps/` 下部分目录（继承自 EMQX 企业版代码）使用 Business Source License 1.1；使用或再分发这些代码前，请查看各子目录中的许可证文件（例如 `apps/emqx_bridge_kafka/BSL.txt`）。
