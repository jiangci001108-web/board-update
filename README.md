# 我的任务看板 · 更新源

这个仓库是「我的任务看板」桌面客户端的**自动更新分发地址**，不是源码仓库。使用软件的同事不需要手动下载这里的文件。

## 客户端怎么更新

1. 客户端启动时、以及之后每隔一段时间自动检查 `version.json`。
2. 发现新版本后，面板顶部会出现更新提示条。
3. 点击「立即更新」，客户端只下载约 **0.4MB** 的 `app-版本号.asar` 增量包。
4. 校验通过后自动覆盖代码并重启，通常几秒钟完成。

如果增量包不可用（例如升级了 Electron 大版本），客户端会自动改为下载完整安装包。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `version.json` | 当前最新版本清单，包含版本号、更新说明、增量包文件名和校验值 |
| `app-x.y.z.asar` | 对应版本的增量代码包，只包含应用代码，不包含 Electron 运行时 |

历史增量包默认只保留最近 2 个；发布脚本会自动删除更早的 `app-x.y.z.asar`。

## 维护者发布

在项目目录执行：

```bash
# 打包并发布到本仓库
node scripts/release.js --github "本次更新说明"

# 同时发布到本机局域网更新服务
node scripts/release.js --http --github "本次更新说明"
```

发布脚本会先上传 `app-x.y.z.asar`，再更新 `version.json`，避免客户端先读到新版本却找不到增量包。

## 下载地址

- 版本清单（jsDelivr CDN）：  
  `https://cdn.jsdelivr.net/gh/jiangci001108-web/board-update@main/version.json`
- 版本清单（GitHub 直连）：  
  `https://raw.githubusercontent.com/jiangci001108-web/board-update/main/version.json`

如果 CDN 短时间内仍显示旧版本，属于缓存延迟；客户端会同时查询 GitHub 接口并选择最高版本号。
