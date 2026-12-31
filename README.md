# 网页爬虫 / 数据抓取开源项目整理

> 整理时间：2026-12-31

## 一句话选型

- **大规模整站抓取** → Scrapy
- **喂给大模型做知识库（转 Markdown）** → Crawl4AI、Firecrawl
- **反爬 + 自适应元素定位 + 一个库全包** → Scrapling
- **让 AI 自己操作浏览器完成任务** → browser-use、Stagehand、ScrapeGraphAI
- **JS/TS 技术栈** → Crawlee、Playwright、Puppeteer
- **只要文章正文** → trafilatura
- **轻量小脚本** → requests + BeautifulSoup
- **不写代码** → Maxun（开源自托管）；Octoparse / Web Scraper（非 Linux）

## 项目总表

| 项目 | 类型 | 语言 | 许可证 | Linux | 强项 | 短板 |
| --- | --- | --- | --- | --- | --- | --- |
| [Scrapling](https://github.com/D4Vinci/Scrapling) | 综合框架 | Python | BSD-3 | ✅ | 自适应元素定位、浏览器指纹伪装、Cloudflare 绕过、Spider 并发/断点续爬、MCP + Agent Skill | 单论反爬资历不如专门的隐身浏览器生态久；自适应匹配可能找错元素，需验收 |
| [Scrapy](https://github.com/scrapy/scrapy) | 大规模爬取框架 | Python | BSD-3 | ✅ | 18 年生态，调度、重试、并发、pipeline、导出 CSV/JSON 全套 | 不自带反爬和 JS 渲染，需外挂 scrapy-playwright |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | AI 抓取 | Python | Apache-2.0 | ✅ | 网页清洗成 LLM 友好 Markdown，自带 crawl 队列、LLM 抽取 | 浏览器栈偏重 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | AI 抓取 | TypeScript / Docker | AGPL-3.0 | ✅ | 爬取 + 搜索 + 站点发现，输出 LLM-ready 数据 | 自托管 6 个容器最重，自托管版无反爬服务 |
| [browser-use](https://github.com/browser-use/browser-use) | Agent 驱动浏览器 | Python | MIT | ✅ | 模型自己规划点哪看哪，适合流程不固定站点 | 慢、贵、结果不稳定，要算 token 成本和失败率 |
| [Stagehand](https://github.com/browserbase/stagehand) | Agent 驱动浏览器 | TypeScript | MIT | ✅ | 在明确代码流程里加语义定位、动作、抽取 | 分页、任务、验收仍需自己组织 |
| [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | LLM 图式抽取 | Python | MIT | ✅ | 用 LLM 与图式流程组织内容提取 | 需要模型，成本随调用量上升 |
| [Crawlee](https://github.com/apify/crawlee) | 爬取框架 | TypeScript / Python | Apache-2.0 | ✅ | HTTP 和浏览器抓取一套 API（Apify 出品） | Python 生态里用得较少 |
| [Playwright](https://github.com/microsoft/playwright) | 浏览器自动化 | JS / Python / Java / .NET | Apache-2.0 | ✅ | 可靠，浏览器渲染标准工具 | 手动写选择器和 BFS，无内置爬取队列 |
| [Puppeteer](https://github.com/puppeteer/puppeteer) | 浏览器自动化 | Node | Apache-2.0 | ✅ | Chrome 自动化事实标准 | 同上，需自己写爬取逻辑 |
| [trafilatura](https://github.com/adbar/trafilatura) | 正文提取 | Python | Apache-2.0 | ✅ | 轻量，只拿文章正文 | 只处理静态页、无爬取 |
| [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/) | HTML 解析 | Python | MIT | ✅ | 装完即用，几 MB | 只能解析，不发请求、不渲染 |
| [Maxun](https://github.com/getmaxun/maxun) | 无代码 | Docker | 见仓库 | ✅ | 点选式，不写代码 | 复杂站点不行 |
| Octoparse / Web Scraper | 无代码 | 桌面 / 插件 | 商业 | ❌ | 点选式 | 只有 Windows / macOS，Linux 服务器用不了 |

## 分项速览

### Scrapling

- 自适应抓取：记录元素结构特征，页面改版后自动重新定位；支持 CSS / XPath 选择器与相似元素查找
- 内置反爬：TLS 指纹伪装、Cloudflare Turnstile 绕过、动态加载（Playwright / Chrome）、会话管理、代理轮换、自动限速、暂停续爬、流式爬取
- 提供 MCP 服务器与 Agent Skill，可接入 Claude Code、Codex 等 AI 工具
- 安装：`pip install "scrapling[fetchers]"` → `scrapling install`；纯解析器 `pip install scrapling`
- 注意：0.5 版本（2026-10）移除了 `DynamicFetcher` 等旧类，老教程会报错

```python
from scrapling.fetchers import Fetcher
page = Fetcher.get("https://quotes.toscrape.com/")
print(page.css(".quote .text::text").getall())
```

### Scrapy

- 2.20.0（2026-11），需 Python；`pip install scrapy`
- JS 页面配 `scrapy-playwright`

### Crawl4AI / Firecrawl

- Crawl4AI 0.9.7（2026-12），Apache-2.0，可直接输出 Markdown 与结构化数据
- Firecrawl 星数最高，AGPL-3.0；自托管需 Docker Compose（6 容器），小内存机器不适合

### browser-use / Stagehand / ScrapeGraphAI

- 由模型参与规划和操作，适合流程不固定的站点；需评估调用成本与成功率

## 运行环境提示

- Linux 是这些项目的主场：Scrapy、Scrapling、Crawl4AI、browser-use、Playwright 等都原生支持
- 带浏览器的框架（Scrapling、Crawl4AI、Playwright）需安装 Chromium 及系统依赖，安装后约 300–600MB 磁盘，内存建议 ≥ 2GB（多页面并发需要更多）
- 纯解析类（Scrapy、BeautifulSoup、trafilatura）很轻，小云主机无压力

## 合规提醒

- 遵守目标站点 robots.txt 与服务条款，不要抓取付费内容、个人隐私数据
- 绕过反爬机制可能违反网站用户协议，请自行评估风险
