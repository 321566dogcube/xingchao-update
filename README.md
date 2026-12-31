# 星潮 XingChao · Android 更新通道

本仓库仅存放星潮安卓版的版本更新清单 [`update.json`](./update.json)，作为 App 内更新检测的 **GitHub 备用源**；官方服务器不可达时，App 仍可从这里发现新版本。

## update.json 字段

| 字段 | 说明 |
| --- | --- |
| `platform` | 平台，固定为 `android` |
| `version` | 版本名，如 `1.5.3` |
| `code` | 整数版本号（versionCode），App 仅在该值大于本机时提示更新 |
| `minCode` | 低于该版本号时强制更新 |
| `force` | 是否强制更新 |
| `url` | APK 下载地址（CDN） |
| `size` | APK 字节数 |
| `sha256` | APK 的 SHA-256，下载完成后校验，防止损坏或被篡改 |
| `notes` | 更新说明（字符串数组） |
| `publishedAt` | 发布时间 |

## 下载与校验

最新安装包地址以 `update.json` 的 `url` 为准。下载后可核对：

```bash
sha256sum xingchao.apk
```

应与清单中的 `sha256` 一致。

> 本仓库只包含版本元数据与说明，不包含应用源码、签名密钥或任何私有配置。
