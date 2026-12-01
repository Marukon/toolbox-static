# 在线工具箱（纯静态版）

纯前端静态在线工具箱，无 PHP 或后端运行环境依赖，可直接部署至任意静态托管平台。

## 功能说明

共包含 **155 个静态页面**，全部在浏览器端完成处理：
- **147 个纯前端工具与对照表页面**
- **7 个纯前端化改造工具**：`uuid`、`guid`、`md5`、`camelcase`、`shortcut`、`favicon`、`refresh`
- **1 个纯离线 IP 归属地查询工具（`/ip/`）**：内置纯真 `QQWry.dat` 离线数据库（位于 `static/data/QQWry.dat`），输入 IPv4 地址后在浏览器本地通过 `DataView` + `TextDecoder('gbk')` 完成检索，无外部网络请求。

## 本地预览

使用任意 HTTP 静态服务器即可预览（`/ip/` 需通过 HTTP/HTTPS 协议加载本地 `QQWry.dat`）：

```bash
npx serve .
# 或
python -m http.server 8080
```

## 静态部署

可直接接入以下平台，构建命令留空，输出目录设为根目录 `.`：
- GitHub Pages
- Cloudflare Pages
- Vercel
- Nginx（将 `root` 指向仓库目录并配置 `404.html`）
