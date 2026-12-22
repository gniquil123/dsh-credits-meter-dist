# dsh-credits-meter-dist

dsh-credits-meter 的**公开发布仓**：只有插件安装包和更新清单，没有源码。

dsh-credits-meter 是 DeepSeek Harness 的插件：按模型定价把每次模型调用消耗的 token 换算成畅算粒，逐轮显示消耗与剩余额度。

源码仓库和它的 Release 页面都是私有的，而插件检查更新时是匿名读取的——GitHub 对私有 Release 的附件只给已登录的用户——
所以安装包和更新清单单独放在这个公开仓库里，插件本身不带任何 Token。

## 里面有什么

每个版本的 Release（tag `vX.Y.Z`）带两个附件：

| 文件 | 用途 |
|---|---|
| `dsh-credits-meter-X.Y.Z.tgz` | 插件安装包（`npm pack` 产物） |
| `latest.json` | 更新清单：版本、发布日期、更新说明、下载地址、SHA-256、大小 |

最新一版清单的固定地址（匿名可读）：

```
https://github.com/gniquil123/dsh-credits-meter-dist/releases/latest/download/latest.json
```

清单格式：

```json
{ "version": "0.18.0", "publishedAt": "2026-12-22", "notes": "…",
  "package": { "url": "https://…/dsh-credits-meter-0.18.0.tgz", "sha256": "…", "size": 50506 } }
```

## 手动安装

1. 从最新 Release 下载 `dsh-credits-meter-X.Y.Z.tgz` 并解包：

   ```sh
   tar -xzf dsh-credits-meter-0.18.0.tgz
   ```

2. 用 DeepSeek Harness 自带的插件命令装进 desktop profile，装完重启桌面端：

   ```powershell
   & "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add .\package -w
   ```

3. 装好后 `%USERPROFILE%\.dsh\profiles\desktop\package.json` 的 `dsh.profile.bundles` 里会出现 `dsh-credits-meter`，重启桌面端即可生效。

## 说明

- 本仓库只放产物，不放源码；产物按「现状」提供，仅供个人使用。
- 安装包内含 `LICENSE`（MITNC-1.0）。
