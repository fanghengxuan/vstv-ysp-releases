# vstv-ysp-releases

本仓库只存放已核验的 Android 安装包（APK）与客户端更新清单，供电视端匿名读取。源码仓库 `fanghengxuan/vstv-ysp` 保持私有。

## 内容约定

- `apk/<filename>`：已核验的 APK，文件名形如 `vstv-<versionName>.apk`
- `latest.json`：当前发布清单，首次发布后出现；不存在表示尚无发布
- 不使用 Git LFS，不存放源码、构建产物或签名密钥

## 客户端读取

`latest.json` 的 `apk.urls` 按顺序尝试（同一仓库、同一路径）：

1. `https://cdn.jsdelivr.net/gh/fanghengxuan/vstv-ysp-releases@main/apk/<filename>`
2. `https://raw.githubusercontent.com/fanghengxuan/vstv-ysp-releases/main/apk/<filename>`

清单字段名固定，客户端按此实现：

```text
{
  "schema": 1,
  "tag": "v15.21",
  "versionName": "2.8.5-ysp15.21",
  "versionCode": 200800701,
  "packageName": "com.vesaa.mytv",
  "minSdk": 21,
  "abis": ["arm64-v8a", "armeabi-v7a"],
  "signingSha256": "<64hex>",
  "publishedAt": "<ISO8601 UTC>",
  "apk": {
    "name": "<filename>",
    "size": <bytes>,
    "sha256": "<64hex>",
    "urls": ["<primary>", "<fallback>"]
  }
}
```

## 来源与校验

APK 来自私有源码仓库 `fanghengxuan/vstv-ysp` 的构建产物，由 `scripts/publish_public_release.py` 校验通过后写入本仓库。发布前校验：

- 包名必须为 `com.vesaa.mytv`
- versionCode 必须大于上一版（默认下界 `200800700`）
- tag 必须与 versionName 对应
- 签名证书 SHA-256 必须为 `45babac49d4602aaca5822629f4c3a05bdbd1fab6f42d2d578111640d8678270`
- `latest.json` 中的大小与 SHA-256 必须与 APK 一致

手动复核：

```sh
shasum -a 256 apk/<filename>
apksigner verify --print-certs apk/<filename>
```

其中 `apksigner` 输出的 `Signer #1 certificate SHA-256 digest` 应为上面的证书指纹。`latest.json` 的 `publishedAt` 使用 ISO8601 UTC。
