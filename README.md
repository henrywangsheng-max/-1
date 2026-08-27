# 旨龙数字档案网站

这是适配 GitHub 与 Cloudflare Pages 的 25 MB 以下部署版本。网页文件位于 `public` 目录，所有图片和视频都已随项目一起包含。

## 上传到 GitHub

1. 在 GitHub 新建一个空仓库。
2. 上传本目录中的 `.gitignore`、`README.md`、`package.json`、`wrangler.toml` 和完整的 `public` 文件夹。
3. 不要上传外层 ZIP 压缩包，也不要只上传 `index.html`。

所有单个文件以及完整 ZIP 压缩包均低于 25 MB，适合 GitHub 网页上传和 Cloudflare Pages 部署。

## 通过 Cloudflare Pages 部署

1. 在 Cloudflare 控制台中进入 `Workers & Pages`，选择 `Create application` > `Pages` > `Connect to Git`。
2. 选择刚才上传的 GitHub 仓库。
3. Framework preset 选择 `None`。
4. Build command 留空。
5. Build output directory 填写 `public`。
6. 保存并部署。

也可以在安装 Node.js 后使用命令行：

```bash
npm install
npm run deploy
```

## 本地预览

直接打开 `public/index.html` 可以浏览。若要模拟线上服务器环境，可运行：

```bash
npx wrangler pages dev public
```

三个视频均保持 1920x1080 H.264 编码并启用了 fast start，适合浏览器渐进加载。图片保持原始像素尺寸并转换为轻量 WebP，以减少加载时间和流量。本版本优先满足 25 MB 以内的上传要求；需要更高码率时，请使用 51 MB 高清版本。
