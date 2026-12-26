# 巡小站 · 从连接失败到恢复验证

[← 返回刘霏的作品集](https://github.com/rubishma)　·　[查看巡小站项目](https://github.com/rubishma/xunxiaozhan)

我在 Windows 上启动一个测试网站，让 Docker 容器里的巡检服务访问它。先停止网站，再重新启动，检查系统能否发现中断、记录恢复，并在容器重建后保留历史。

## 一次故障，三次检查

| 检查时间 | 返回结果 | 处理结果 |
| --- | --- | --- |
| 11:36:54 | HTTP 200 | 确认网站可访问 |
| 11:37:29 | 连接失败 | 记录故障事件 #2 |
| 11:38:21 | HTTP 200 | 同一事件标记为已恢复 |

以上是 2026 年 10 月 2 日本机手动检查的北京时间。两次检查相隔 52 秒，网站实际恢复的时刻可能更早。[查看网络演练原始记录](https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-11-container-network.md)

**排查时先看请求从哪里发出。** 宿主机上的浏览器可以用 `127.0.0.1` 访问测试网站。这个地址在容器里指向容器自身，因此我在 Docker Desktop 中使用 `host.docker.internal:18765` 访问 Windows 上的服务。

**怎样判断故障结束？** 连续失败归到同一次事件，首次检查正常时记录恢复。暂停检查只会停止采集，不能据此将故障标成已恢复。

## 重建和恢复后，如何核对数据

1. **[验证容器重建](https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-12-container-data.md)**　保留 Docker 命名卷，删除并重新创建容器。核对后仍有 2 个目标、51 条检查记录、3 次故障事件。
2. **[验证备份导出](https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-13-container-backup.md)**　将 SQLite 快照从容器导出到 Windows，比对两端文件的哈希值，确认副本一致。
3. **验证恢复结果**　恢复到一个新文件，保留原库。独立校验通过，目标数、检查数、事件数、暂停目标数和最后目标编号一致，另对 4 张表逐行比对。

## 巡检面板预览

下图取自离线演示，使用模拟数据展示界面。上面的演练结果来自本机测试环境。

![巡小站离线演示界面，数据为模拟数据](https://raw.githubusercontent.com/rubishma/xunxiaozhan/main/docs/assets/demo-desktop.png)

[查看系统架构](https://github.com/rubishma/xunxiaozhan/blob/main/docs/architecture.md)　·　[操作手册](https://github.com/rubishma/xunxiaozhan/blob/main/docs/usage.md)　·　[返回作品集](https://github.com/rubishma)
