# GOUGOMC_CORDPE

GOUGOMC_CORDPE 是一个用 Go 编写的 Minecraft 基岩版**跨服代理**（反向代理），目标游戏版本 **1.26.60**。

玩家连接唯一的入口地址，由代理转发到若干后端服务器（例如 GOUGOMC_CORE），切换服务器无需重新连接。定位与 WaterdogPE 相同。

不依赖任何第三方库：RakNet 传输、协议编解码、会话转发等全部为原生实现，仅使用 Go 标准库。

## 现状

早期开发阶段。当前仓库包含项目骨架与入口程序。

## 功能计划

- [ ] 入口监听：RakNet（UDP）与 NetherNet 信令（TCP）双通道
- [ ] 下游服务器池与配置化路由（初始服、目标服选择）
- [ ] 登录转发：登录链透传到后端，代理不持有玩家账号
- [ ] 无感切服：TransferPacket / 数据包转译，进度与背包保持
- [ ] 会话管理：连接保持、超时、断线重连
- [ ] 多后端版本兼容
- [ ] 监控与转发统计

## 构建

要求 Go 1.26 及以上。

```bash
go build -o bin/gougomc-cordpe ./cmd/gougomc-cordpe
```

## 运行

```bash
./bin/gougomc-cordpe
```

## 目录结构

```
cmd/gougomc-cordpe/   程序入口
internal/             内部包（ingress / session / downstream 等，按计划逐步建立）
docs/                 文档
```

## 开发约定

- 仅使用 Go 标准库，不引入第三方依赖。
- 提交信息用中文，格式为「模块: 做了什么」。

## 协议

开源协议尚未选定，正式发布前将从 GPL 系列中确定。
