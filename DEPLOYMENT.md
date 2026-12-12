# 部署指南（openvpn.wiki）

本项目为纯静态 HTML + 原生 CSS 网站，**无需任何构建步骤**，直接将整个项目目录上传至静态托管平台或 Web 服务器即可上线。

---

## 方式一：Cloudflare Pages（推荐，零构建配置）

1. 将当前项目目录推送到 GitHub / GitLab 仓库，或直接在 Cloudflare Pages 选择 **Direct Upload** 上传整个文件夹。
2. 若关联 Git 仓库：
   - **Framework preset**：`None`
   - **Build command**：留空（无需构建）
   - **Build output directory**：`/`（根目录）
3. 在 **Custom domains** 中绑定 `openvpn.wiki`，并将 `www.openvpn.wiki` 配置 301 重定向至 `https://openvpn.wiki/`。

---

## 方式二：Vercel / Netlify / GitHub Pages

- **Vercel / Netlify**：直接导入仓库或拖拽文件夹上传，Build Command 留空，发布目录设为根目录 `.`，绑定域名 `openvpn.wiki`。
- **GitHub Pages**：在仓库 **Settings → Pages** 选择主分支根目录 `/`，并在 Custom domain 填入 `openvpn.wiki`。

---

## 方式三：自有服务器 + Nginx

1. 将整个项目目录上传到服务器（如 `/var/www/openvpn.wiki/`）。
2. 参考 Nginx 配置：

```nginx
server {
    listen 80;
    server_name openvpn.wiki www.openvpn.wiki;
    return 301 https://openvpn.wiki$request_uri;
}

server {
    listen 443 ssl http2;
    server_name www.openvpn.wiki;
    # ssl_certificate / ssl_certificate_key 配置
    return 301 https://openvpn.wiki$request_uri;
}

server {
    listen 443 ssl http2;
    server_name openvpn.wiki;

    root /var/www/openvpn.wiki;
    index index.html;

    # ssl_certificate /etc/letsencrypt/live/openvpn.wiki/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/openvpn.wiki/privkey.pem;

    error_page 404 /404.html;

    location ~* \.(css|js|svg|xml)$ {
        expires 30d;
        add_header Cache-Control "public";
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 上线后验证清单

1. 检查 `https://openvpn.wiki/robots.txt`、`https://openvpn.wiki/sitemap.xml`、`https://openvpn.wiki/rss.xml` 与 `https://openvpn.wiki/llms.txt` 均正常返回 `200 OK`。
2. 在 **Google Search Console** 与 **Bing Webmaster Tools** 验证 `https://openvpn.wiki` 并提交 `https://openvpn.wiki/sitemap.xml`。
3. 在本地直接双击 `index.html` 与任意子页面（`file://` 协议），确认 CSS、图片、导航与站内搜索均正常加载无断链。
