# 档案管理知识库 · SEO 测试站

一个用于练习 SEO 的本地静态站，主题贴近档案管理实务，方便后续往里写真实内容。

## 文件结构

```
seo-test-site/
├── index.html                        首页
├── about.html                        关于页
├── articles/
│   ├── archive-basics.html           档案基础文章
│   └── metadata-workflow.html        元数据流程文章
├── css/
│   └── style.css                     样式
├── sitemap.xml                       站点地图
├── robots.txt                        抓取规则
└── README.md                         本说明
```

## 本地运行

在 `seo-test-site` 目录下执行：

```
python -m http.server 8000
```

浏览器打开 `http://localhost:8000`。

直接双击 `index.html` 也能看，但用本地服务器的方式更接近真实站点，相对路径不会出问题。

## SEO 元素对照（练习时逐项检查）

| 元素 | 位置 | 说明 |
|------|------|------|
| title | 每个页面 `<head>` | 含核心关键词，不同页面不重复 |
| meta description | 每个页面 `<head>` | 准确概括内容，控制字数 |
| canonical | 每个页面 `<head>` | 指向 https://hjj345456.github.io/ 对应页面 |
| JSON-LD | 每个页面 `<head>` | WebSite / AboutPage / Article 三类 |
| H1 | 每个页面正文 | 每页唯一 |
| H2/H3 | 文章页 | 层级递进 |
| 内链 | 导航、正文、面包屑 | 页面之间互相链接 |
| sitemap.xml | 站点根目录 | 列出 4 个可收录页面（练习页已排除） |
| robots.txt | 站点根目录 | 放行抓取并声明 sitemap |
| noindex | 练习页 `<head>` | 纯工具页不进索引，避免浪费抓取配额 |

## 练习建议

1. 改首页的 title，试试加上“档案管理”相关关键词
2. 给某篇文章补一张图片，并写正确的 `alt`
3. 增加一篇新文章，同时更新 `sitemap.xml`
4. 故意把 `robots.txt` 改成 `Disallow: /`，观察搜索引擎抓取变化
5. 在文章里加一个“常见问题”小节，用长尾问句做 H3 标题，练习话题集群
6. 把练习记录页的 noindex 去掉，观察 GSC 里索引状态的变化（做完记得改回来）

## 重要说明

- 本站已按 GitHub Pages 部署准备，公网地址为 `https://hjj345456.github.io/`。
- canonical、JSON-LD、sitemap、robots.txt 中的域名均已指向该地址，无需再替换。
- 练习记录保存在浏览器本地，不依赖云服务。
- 同时可以用 `ziyuan.baidu.com`（百度搜索资源平台）练习同样的流程。

## 下一步

1. 有域名后部署上线
2. 用 DNS TXT 或 HTML 文件方式验证站点所有权
3. 提交 sitemap
4. 等搜索引擎抓取后，查看抓取统计和索引报告

> 注：本站已实际部署于 https://hjj345456.github.io/ ，上述步骤均已完成，此清单仅作流程留档。
