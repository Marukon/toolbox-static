# 在线工具箱（纯静态版）

纯前端静态在线工具箱，无 PHP 或后端运行环境依赖，可直接部署至任意静态托管平台。

## 分支说明

- `master`（当前分支）：纯静态版本，共包含 154 个页面（原 147 个纯前端工具与对照表页面 + 7 个已改造为纯前端 JS 的工具：`uuid`、`guid`、`md5`、`camelcase`、`shortcut`、`favicon`、`refresh`）。
- `dynamic`：ThinkPHP 8.0 动态版源码、静态构建脚本 `build-static.py`，以及单独隔离的 11 个依赖服务端或受 CORS 限制的工具模板（`pending-bc/`）。

## 本地预览

使用任意静态文件服务器即可预览（根目录直接指向仓库根目录）：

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

## 已移除的服务端工具

以下原动态版工具因依赖服务端抓取、离线库或受浏览器 CORS 限制，未包含在本分支中（完整模板与说明保存在 `dynamic` 分支的 `pending-bc/` 目录）：
- **Group B（可改用支持 CORS 的公共接口）**：`ip`、`whois`、`lishishangdejintian`
- **Group C（需服务端或 Serverless 代理）**：`caiji`、`chameta`、`checkkeyword`、`checkurl`、`gzip`、`webstatus`、`checkweixin`、`chaicp`
