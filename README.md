# 更绅士的第五 · 安卓版更新清单

这个仓库就是安卓版 App 的「更新推送」数据源（公开仓库，只放清单和下载页，不放 APK 本体）。

| 文件 | 作用 |
|---|---|
| `update.json` | App「检查更新」读的清单：`version` / `versionCode` / `notes` / `downloadUrl` / `apkUrl` / `pageUrl` |
| `index.html` | 给人看的下载页（发布于 doubao-html：app_17ma30thrh7，线上地址 https://4mp46xbf1ampn.doubao.link/app/app_17ma30thrh7 ）。打开时现读线上 `update.json`，实时显示版本号、更新说明、下载按钮 |

## App 读清单的顺序

1. **GitHub Contents API（永远最新，无 CDN 缓存，主力）**：
   `https://api.github.com/repos/chent4370-hue/fifthpocket-update/contents/update.json`（请求头 `Accept: application/vnd.github.raw`）。匿名限流 60 次/小时/IP，够用。
2. 第 1 步失败（限流/不通）时，下面 6 个 CDN 候选并发拉，谁先返回有效清单用谁：
   1. `https://gcore.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
   2. `https://testingcf.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
   3. `https://fastly.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
   4. `https://cdn.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
   5. `https://raw.githubusercontent.com/chent4370-hue/fifthpocket-update/main/update.json`
   6. `https://github.com/chent4370-hue/fifthpocket-update/raw/main/update.json`

> 注意：jsDelivr 对分支文件有约 12 小时缓存（`s-maxage=43200`），purge 后部分镜像仍可能滞后数分钟。所以 App 和下载页都先走 api.github.com，jsDelivr 只作兜底。

## 以后怎么推新版本 / 改下载链接

只改 `update.json`，别的一律不用动：

```json
{
  "version": "1.5.6",
  "versionCode": 26,
  "notes": "1. 一行一条\n2. …",
  "downloadUrl": "网盘 / 飞书云盘 / 任何链接",
  "apkUrl": "",
  "pageUrl": "https://4mp46xbf1ampn.doubao.link/app/app_17ma30thrh7"
}
```

- `versionCode` 必须大于 App 当前 versionCode，客户端靠它判断有没有新版。
- `downloadUrl`：App「打开下载链接」「复制链接」和下载页按钮都读它。
- `apkUrl`：可选，填 APK 直链（.apk）时 App 弹窗主按钮变成「下载并安装」，走系统下载器。

## 说明

- 下载链接不写死在 APK 里，也不写死在下载页 HTML 里：换链接 = 改 `update.json` 的 `downloadUrl` 一行，App 弹窗和下载页同时生效，不用重新出包。
- 当前清单：v1.5.5 (25)，APK 飞书云盘链接 https://my.feishu.cn/file/AGnKbwhH2oqizmxu5tucIgRZnid
