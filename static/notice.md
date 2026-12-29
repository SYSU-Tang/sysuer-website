# 通知示例

## 通知 JSON 示例

```json
{
  "notices": [
    {
      "id": "2026-12-update-231",
      "title": "发现新版本 2.3.1",
      "title_en": "New Version 2.3.1 Available",
      "content": "修复了若干显示问题并优化多主题切换性能，你可以前往更新页或直接下载安装包。",
      "content_en": "Fixed several UI issues and improved multi-theme switching performance.",
      "level": "info",
      "priority": 20,
      "actions": [
        {
          "type": "update",
          "label": "前往更新",
          "label_en": "Update Page"
        },
        {
          "type": "download",
          "url": "https://github.com/SYSU-Tang/Sysuer/releases/latest/download/app-release.apk",
          "fileName": "Sysuer-2.3.1.apk",
          "label": "直接下载 APK",
          "label_en": "Download APK"
        },
        {
          "type": "external",
          "url": "https://github.com/SYSU-Tang/Sysuer/releases/latest",
          "label": "浏览器查看",
          "label_en": "Open Release"
        }
      ]
    },
    {
      "id": "2026-12-maintenance",
      "title": "教务系统今晚维护",
      "title_en": "Academic System Maintenance Tonight",
      "content": "**2026-12-28 23:00 至次日 02:00** 教务系统例行维护，期间课表与成绩查询可能暂不可用。",
      "content_en": "The academic system will undergo maintenance from **23:00 to 02:00** tonight.",
      "level": "warning",
      "priority": 10,
      "minVersion": 1900,
      "maxVersion": 9999,
      "startTime": "2026-12-28 20:00",
      "endTime": "2026-12-29 02:00",
      "actions": [
        {
          "type": "view",
          "url": "https://jwxt.sysu.edu.cn/",
          "label": "教务官网",
          "label_en": "JWXT"
        },
        {
          "type": "route",
          "target": "course_schedule",
          "label": "查看课表",
          "label_en": "Schedule"
        },
        {
          "type": "share",
          "target": "提醒：今晚 23:00-02:00 教务系统维护，请提前查看课表。",
          "label": "分享提醒",
          "label_en": "Share"
        }
      ]
    },
    {
      "id": "2026-12-legacy-single",
      "title": "关于期末评教的通知",
      "url": "https://pjxt.sysu.edu.cn/",
      "actionText": "立即查看",
      "actionText_en": "View",
      "level": "info",
      "priority": 1
    }
  ]
}
```

## 字段说明

| 字段 | 必填 | 默认值 | 说明 |
| --- | :---: | --- | --- |
| `id` | 是 | - | 通知唯一标识；用户关闭后按此 ID 本地记录 |
| `title` | 是 | - | 标题（单行展示） |
| `title_en` | 否 | `""` | 英文标题；为空时回退到 `title` |
| `content` | 否 | `""` | 正文，通知条中显示单行摘要，点击弹窗用 Markdown 渲染全文 |
| `content_en` | 否 | `""` | 英文正文；为空时回退到 `content` |
| `level` | 否 | `"info"` | `info` / `warning` / `error`（同时兼容 `warn`、`critical`、`urgent`） |
| `url` | 否 | `""` | 跳转链接（在内置 `Browser` 中打开）；无 `content` 时点击直接跳转 |
| `actionText` | 否 | `""` | 详情弹窗跳转按钮文案；为空时使用系统默认“查看详情” |
| `actionText_en` | 否 | `""` | 英文按钮文案 |
| `dismissible` | 否 | `true` | 是否允许用户关闭；`false` 时即使本地曾记录过该 ID 仍会展示 |
| `enabled` | 否 | `true` | 设为 `false` 可临时下线该通知 |
| `priority` | 否 | `0` | 优先级，数值越大越靠前；同优先级按 `error > warning > info` 排序 |
| `minVersion` / `maxVersion` | 否 | 无限制 | 匹配的 `versionCode` 闭区间（当前为 `1945`） |
| `startTime` / `endTime` | 否 | 无限制 | 支持毫秒时间戳、ISO-8601（`2026-12-28T12:00:00Z`）、`yyyy-MM-dd HH:mm[:ss]`、`yyyy-MM-dd`（后两者按设备本地时区解析） |
