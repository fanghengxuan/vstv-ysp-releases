# vstv-ysp Releases

[vstv-ysp](https://github.com/fanghengxuan/vstv-ysp) Android 客户端的发布仓库，提供已签名安装包与客户端更新清单。

## 下载

- **最新版本**：从 [`latest.json`](latest.json) 获取当前 APK 与下载地址，或前往 [Releases](../../releases/latest)
- **历史版本**：见 [Releases](../../releases) 或 `apk/` 目录
- **版本说明**：见 [`notes.json`](notes.json)

## 校验

- APK 的 SHA-256 见 `latest.json` 及对应 Release 附件
- 签名证书 SHA-256：`45babac49d4602aaca5822629f4c3a05bdbd1fab6f42d2d578111640d8678270`

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `apk/` | 已签名 APK |
| `latest.json` | 当前版本与更新清单（客户端更新检查入口） |
| `notes.json` | 各版本更新说明 |

## 说明

- 应用包名：`com.vesaa.mytv`；支持 Android 5.0+（API 21），`arm64-v8a` / `armeabi-v7a`
- 源码仓库为私有；本仓库仅存放发布产物与更新元数据
- 基于 [VsTV](https://github.com/vesaaa/vstv)（MIT）
