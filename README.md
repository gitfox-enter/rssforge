# rssforge — 羊毛线报 RSS 生成引擎

基于 GitHub Actions 的**公开仓免费额度**自动抓取线报/羊毛站点，生成精炼 RSS feed。
无需服务器，无需付费。

## 订阅地址（粘贴进任何 RSS 阅读器）

```
https://raw.githubusercontent.com/gitfox-enter/rssforge/main/feed.xml
```

- `feed.xml` — 全量精炼流（过滤导航页/乱码，价格优先排序）
- `feed.json` — 同样的条目，JSON 格式（脚本消费用）
- `daily_essence.json` — 每日精华 top20（带价格的优先）
- `items_latest.json` — 原始抓取条目（调试用）

## 架构：一公一私

| 仓 | 可见性 | 内容 |
|---|---|---|
| `rssforge`（本仓） | **公开** | 引擎代码 + workflow + 生成的 feed 产物。公开仓 Actions 标准 runner **免费额度无限**，所以抓取跑在这里 |
| `rss-config` | 私有 | 真实订阅源清单（`sites.yaml`）+ 去重记录（`hash_record.txt`）+ 抓取状态 |

**为什么要拆两仓**：公开仓 Actions 免费、feed 产物公网可读；私有仓的订阅源清单、去重记录
不外泄但仍需被 workflow 读到。真实 `sites.yaml` 以 **Actions secret `SITES_YAML`** 形式
存在本仓，workflow 运行时注入，不进 git 历史。

## 如何改抓取源

1. 打开本仓 **Settings → Secrets and variables → Actions**
2. 编辑 secret **`SITES_YAML`**（内容为 YAML，同 `sites.yaml.example` 的格式）
3. 保存后手动触发一次 **Actions → 站点抓取 → Run workflow**，或等下一个 30 分钟周期

> 不需要 clone 本仓改文件提交 —— 配置在 secret 里，代码零改动。

## 手动触发一次

Actions 页 → **站点抓取 + RSS 生成** → **Run workflow**（不依赖 cron，随时可跑）。

## 运行节奏

- cron `*/30 * * * *`（每 30 分钟，北京时间）
- 单轮超时 50 分钟，`concurrency` 保证同一时刻只有一轮在跑
- 抓取结果在轮末统一 commit 到本仓 main

## 配置示例

见 [`sites.yaml.example`](sites.yaml.example)。

## 引擎代码

- `crawl.py` + `crawler/` — 抓取引擎（多 parser：线报/论坛/RSS/软件站）
- `feed.py` — 后处理：items → 过滤/价格打分 → feed.xml / feed.json / daily_essence.json
- `common.py` — 公共工具
- `requirements.txt` — 依赖（含 playwright，JS 渲染站点用）

## 隐私红线

- 真实 `sites.yaml` 只在 secret 里，**绝不提交**
- feed 产物（feed.xml 等）公开可读是刻意设计 —— 这就是订阅入口
- 抓取状态文件（hash_record.txt / items.json）随产物提交在同仓，无跨仓 token
