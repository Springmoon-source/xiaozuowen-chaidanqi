# 小作文拆弹器

把争议长文拆成事实骨架、时间线、证据链和待核查问题，让用户先看清，再决定是否站队。
不做网络法官，不判断真假，不给作者定性。

## 运行
直接打开 `index.html` 即可（单文件、本地运行、演示样本全部虚构）。

## 功能
- 原文逐句三色高亮：可核查陈述 / 单方推测 / 情绪话术
- 一键脱水：折叠情绪段，只剩事实骨架
- 时间线抽取、证据链识别、灵魂三问
- 一键复制理性回复

## 知乎开放能力接入（S3 技术指南）
- 知乎搜索：`GET https://developer.zhihu.com/api/v1/content/zhihu_search?Query=...&Count=10`
- 知乎热榜：`GET https://developer.zhihu.com/api/v1/content/hot_list?Limit=10`
- 鉴权：`Authorization: Bearer <Access Secret>` + `X-Request-Timestamp`；Access Secret 在 developer.zhihu.com 个人中心创建，页面本地填入，不写入代码仓库。

## 文档
产品说明计划书见 `PRODUCT-PLAN.md`，演示视频见 `demo.mp4`。

知乎黑客松 S3 参赛作品，主题：AI × 知识与探索。
