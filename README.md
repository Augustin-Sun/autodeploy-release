# AD 部署工具 · 授权版发布页

在 NAS / Linux 主机上一键自动部署并验收影音、文件、隐私、开发、运维类软件与套装。本工具需授权码运行。

## 下载

到 [Releases](https://github.com/Augustin-Sun/autodeploy-release/releases) 下载最新版 `autodeploy-v*.tar.gz`，解压后按包内 `CUSTOMER-README.md` 操作。

## 快速开始

```bash
tar -xzf autodeploy-v0.4.0.tar.gz && cd autodeploy
chmod +x autodeploy
./autodeploy machine-id     # 获取机器码，发给服务方换授权码
./autodeploy doctor         # 体检（无需授权码）
./autodeploy --license "AD1.xxxx.yyyy" install --app <软件名> --base /opt/auto-deploy --bind 0.0.0.0 --ack
```

## 说明

- 授权码一机一码、单次生效、有有效期；无码/错码/过期/换机器均无法部署。
- 支持 19 个软件、6 个套装，详见发布包内 `SOFTWARE-LIST.md`。
- 仅监听 127.0.0.1（除非显式 `--bind`），不自动开放公网。
