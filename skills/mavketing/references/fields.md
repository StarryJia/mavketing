# 国内平台发布字段速查

2026-12-13 对照公开资料整理，未登录逐项实测。只查本次用到的入口，优先看当前编辑页。第三方分享接口能说明可带入的字段，手工发布的限制可能不同。表中列出备稿建议，未注明的必填状态需现场确认。

| 发布入口 | 交稿时放在哪里 | 核对依据 |
| --- | --- | --- |
| 小红书 · 图文笔记 | 交标题、正文和必需的图片。把 `#话题` 写进正文。小工具入口标题、正文可选，上限分别为 20、1000 字，话题一起计入正文复核。 | [图文参数](https://agora.xiaohongshu.com/doc/android) · [小工具发布页](https://miniapp-sandbox.xiaohongshu.com/minitool/doc) · [正文话题示例](https://fe.xiaohongshu.com/ditto/vincent/adec82d954a84a9486514c0a09e5f6d6?fullscreen=true&naviHidden=yes) |
| 微博 · 普通微博 | 一段可直接粘贴的正文，首句直接开场。按需在文中写 `#话题词#`，可配图。 | [发微博](https://kefu.weibo.com/faqdetail?id=15745) · [话题写法](https://kefu.weibo.com/faqdetail?id=14967) |
| 知乎 · 回答 | 给出原问题链接或题目定位，写回答正文，沿用原问题。 | [创作者手册 · 问答](https://www.zhihu.com/knowledge-plan/manual) |
| 知乎 · 文章 | 标题和正文分开，待绑定的话题单列。 | [创作者手册 · 话题](https://www.zhihu.com/knowledge-plan/manual) |
| 少数派 · 文章 | 标题、正文，可另交题图和标签。自荐另选利益相关声明，注意对生成内容的限制。 | [编辑器手册](https://manual.sspai.com/guides/using-the-editor/) · [审阅规则](https://manual.sspai.com/guides/review-procedure/) |
| 小众软件 · 早期产品 | 选「讨论分享 → alpha」，标题、正文分开。标签有合适的再单列。发现频道另有要求。 | [版块实例](https://meta.appinn.net/c/discuss-and-share/alpha/82) · [提交规则第 19 条](https://meta.appinn.net/t/topic/43728) |
| V2EX · 新主题 | 发布接口要求节点和标题，正文可选。社区明确要求勿发送人工智能生成内容。可供作者研究需求，提醒作者另选允许发布的去处。 | [主题参数](https://edge.v2ex.com/help/api) · [社区说明](https://www.v2ex.com/about) |
| 微信公众号 · 文章 | 备好标题、正文和封面，署名、摘要另列供选填。别与图片消息混用。 | 社区教程 [文章编辑](https://cloud.tencent.com/developer/news/578111) · [服务号](https://cloud.tencent.cn/developer/news/2805442) |
| 抖音 · 图文 | 备图片和带话题的文案。分享入口可能另有短标题，按实际入口拆分，勿把接口里的 title 一概当成独立标题。 | [图文参数](https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/video-management/douyin/create-image-text/create-image-text/) · [移动分享](https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/sdk/mobile-app/share/ios) |
| 哔哩哔哩 · 动态 | 备好动态正文和所需媒体。参加已有话题时，另给作者要选的话题名，核对当前动态入口。 | [站方话题说明](https://www.bilibili.com/opus/588340129341496236) |

话题文本粘贴后未必自动关联。需要点选的，提醒作者在编辑器确认。遇到表外平台或不同内容类型，现查对应入口，别借用另一种格式。
