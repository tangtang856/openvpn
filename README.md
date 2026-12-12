# openvpn.wiki — 纯静态极速网站（纯 HTML + 原生 CSS）

本项目为域名 `https://openvpn.wiki` 打造的纯静态网站，围绕「机场 VPN 节点」与「首选机场VPN推荐」核心主题组织内容。

**架构特点**：
- **零构建器、零外部框架**：仅使用纯 HTML、原生 CSS（`css/style.css`）与极轻量本地搜索脚本（`js/search-data.js`），无需安装 Node.js 或任何打包工具，实现秒开加载速度。
- **100% 标准相对路径**：全站所有 CSS、JS、图片和站内页面跳转链接均严格使用相对路径（如 `css/style.css`、`../css/style.css`、`recommendations/index.html`），严禁以 `/` 开头的根绝对路径，**在本地直接双击 `index.html`（`file://` 协议）与部署到正式域名后均可完美加载与跳转**。

## 目录结构

```text
openvpn.wiki/
├── index.html                  # 首页（双击即可在浏览器直接预览）
├── 404.html                    # 404 错误页
├── robots.txt                  # 搜索引擎抓取规范
├── sitemap.xml                 # 站点地图
├── rss.xml                     # RSS 订阅源
├── llms.txt                    # 生成式搜索/AI 友好的站点说明
├── favicon.svg                 # 站点图标
├── css/
│   └── style.css               # 全站原生响应式 CSS
├── js/
│   └── search-data.js          # 站内搜索索引与原生筛选脚本（兼容 file://）
├── images/                     # 16 张本地语义化 SVG 插画/信息图
├── recommendations/            # 机场推荐栏目与文章
├── rankings/                   # 机场排行栏目（含排行表）与文章
├── reviews/                    # 机场测评栏目与文章
├── knowledge/                  # 知识库栏目与文章
├── tutorials/                  # 使用教程栏目与文章
├── blog/                       # 博客文章栏目与文章
├── archive/                    # 全站归档与分页（index.html、page-2.html）
├── tags/                       # 主题标签索引与聚合列表
├── search/                     # 站内搜索页
├── about/                      # 关于页面
├── contact/                    # 联系页面
├── privacy/                    # 隐私说明页面
└── templates/
    └── article-template.html   # 新增纯 HTML 文章标准模板
```

## 本地预览与持续维护

- **本地预览**：直接双击根目录 `index.html` 即可在浏览器中完整预览和点击跳转全部页面（包括样式、图片、导航与站内搜索）。
- **新增文章**：
  1. 复制 `templates/article-template.html` 到对应栏目目录（如 `recommendations/new-guide.html`）。
  2. 修改标题、摘要、canonical URL、更新时间、核验说明、正文内容，保持所有内部链接与资源使用 `../` 相对路径。
  3. 同步在对应栏目 `index.html`、`archive/index.html`、`js/search-data.js`、`sitemap.xml` 与 `rss.xml` 中追加该文章条目。
- **部署上线**：请参阅 [DEPLOYMENT.md](./DEPLOYMENT.md)。
