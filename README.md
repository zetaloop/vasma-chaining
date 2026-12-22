> [!TIP]
> 不再维护，因为我们有了更好的 [zetaloop/Overcast](https://github.com/zetaloop/Overcast)

# Vasma Chaining

该分支仅为上游 [mack-a/v2ray-agent](https://github.com/mack-a/v2ray-agent) 项目添加了一点儿实验性的好玩的功能。

- VLESS 链式代理
- 按用户管理分流规则
- IPv4 分流
- 编辑全局优先直连
- 可以取消 geosite 自动更新任务
- 可以使用 GitHub Token 防止限流

同上游，[AGPL-3.0](LICENSE)。

### 安装

运行以下指令安装，脚本安装在 `/etc/v2ray-agent/install.sh`，输入 `vasma` 运行脚本。

也可以依次传入菜单编号快速执行，例如 `vasma 17` 更新脚本、`vasma 16 1 7` 更新 Xray geosite、geoip 资源、`vasma 11 1 1` 查看 WARP IPv4 分流。

```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/zetaloop/vasma-chaining/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh
```

### 支持

请联系您喜欢的 AI 工具来获得支持和帮助，或者问问身边的猫猫吧。
