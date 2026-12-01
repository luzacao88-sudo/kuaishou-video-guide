# 多平台分享链接解析 API 与排错指南

面向要在后端接入抖音、快手、小红书、视频号等多平台分享链接的开发者。

1. 用 `POST /api/parse` 提交链接，或把完整分享文案放在 JSON 的 `text` 字段中。
2. 使用 `X-API-Key` 请求头鉴权。遇到 401 时检查 Key 和代理转发。
3. 结合 HTTP 状态和 `succ` 定位解析问题。解析成功后，再单独检查视频或图片请求。

[项目首页](https://github.com/luzacao88-sudo/video_analysis) · [API 文档](https://video.zacao.top/docs)

<!-- daily-article:start -->
## 最新文章

- [2026-12-01 · 快手短链解析失败别再踩坑：一份去水印 API 排查清单](articles/2026-12-01.md)
- [历史文章](articles/)
<!-- daily-article:end -->
