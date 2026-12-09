# zyh-ble（公告仓库，只放公告）

这个目录对应 GitHub 仓库 `3136534120/zyh-ble`，本地文件夹名和仓库名一致，都是 `zyh-ble`。

## 目录结构

```
zyh-ble/
└── docs/
    └── announcement.json      ← 客户端从这里拉公告，路径不能变
```

## 改公告的流程

1. 编辑 `docs/announcement.json`
2. 打开 GitHub Desktop，左侧 Changes 会显示 1 个改动文件
3. 左下角 Summary 写一句说明，点 `Commit to main`
4. 点右上角 `Push origin`
5. 等 1–3 分钟（raw 地址有缓存），客户端下次启动就能看到新公告

## 字段说明

- `enabled`：总开关，`false` 就完全不弹公告
- `id`：公告编号，换一个才会重新弹（`once: true` 时靠它判断是否已看过）
- `title` / `body`：显示的标题和正文，正文换行用 `\n`
- `images`：图片地址数组，最多 4 张，必须是 `https://` 开头的 raw 直链
- `link` / `linkText`：可选的跳转按钮
- `button`：确认按钮文字
- `minVersionCode` / `maxVersionCode`：安卓 versionCode 范围
- `minPcVersion` / `maxPcVersion`：桌面端版本范围，低于或高于都不显示
- `platforms`：`["android", "pc"]`，控制在哪端显示

## 不要放在这里的东西

- 源码（`WaterValveBLE_Web.py`、`android/` 等）—— 这个仓库是公开的
- 安装包 —— apk 和 exe 走 GitHub 网页的 Releases 上传，不要提交到仓库里