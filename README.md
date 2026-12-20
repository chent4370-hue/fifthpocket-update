# 更绅士的第五 · 安卓版更新清单

这个仓库就是安卓版 App 的「更新推送」数据源（公开仓库，只放清单和下载页，不放 APK 本体）。

| 文件 | 作用 |
|---|---|
| `update.json` | App「检查更新」读的清单：`version` / `versionCode` / `notes` / `downloadUrl` / `apkUrl` / `pageUrl` |
| `index.html` | 给人看的下载页：打开时现读同目录 `update.json`，实时显示版本号、更新说明、下载按钮 |

## App 读清单的地址（按顺序并发试，谁先返回用谁）

1. `https://gcore.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
2. `https://testingcf.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
3. `https://fastly.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
4. `https://cdn.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json`
5. `https://raw.githubusercontent.com/chent4370-hue/fifthpocket-update/main/update.json`
6. `https://github.com/chent4370-hue/fifthpocket-update/raw/main/update.json`

下载页地址：`https://gcore.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/index.html`

## 以后怎么推新版本 / 改下载链接

只改 `update.json`，别的一律不用动：

```json
{
  "version": "1.5.6",
  "versionCode": 26,
  "notes": "1. 一行一条\n2. …",
  "downloadUrl": "夸克网盘 / 飞书云盘 / 任何链接",
  "apkUrl": "",
  "pageUrl": "https://gcore.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/index.html"
}
```

- `versionCode` 必须大于 App 当前 versionCode，客户端靠它判断「有新版」。
- `downloadUrl`：App「打开下载链接」「复制链接」和下载页按钮都读它。
- `apkUrl`：可选，APK 直链（以 .apk 结尾）。填了以后 App 弹窗多一个「下载并安装」直接走系统下载器。

改完提交到 `main` 分支后，jsDelivr 会缓存分支文件，需要刷一下缓存（在电脑上跑一次即可）：

```
curl "https://purge.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/update.json"
curl "https://purge.jsdelivr.net/gh/chent4370-hue/fifthpocket-update@main/index.html"
```

也可以直接让助手改：助手会用 GitHub 接口更新 `update.json` 再 purge。

## 说明

- **下载链接不写死在 APK 里，也不写死在下载页 HTML 里**：APK 只存上面 6 个清单地址；`index.html` 每次打开都 `fetch('update.json')` 现读。所以换链接 = 改 `update.json` 的 `downloadUrl` 一行，App 和下载页同时生效。
- `raw.githubusercontent.com` 在国内直连经常不通，所以前四个 jsDelivr 镜像是主力，5/6 只是兜底。
- App 端逻辑在 `D:\FifthPocket\Android\FifthPocketAndroid\app\src\main\java\com\fifthpocket\app\core\UpdateManager.kt`，UI 在 `...\ui\UpdateUi.kt`。
