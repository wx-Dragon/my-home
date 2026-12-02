# HUAL Home

一个基于 **Vue 3 + Vite** 的个人主页，修改自 [imsyy/home](https://github.com/imsyy/home)。

项目包含加载动画、站点简介、一言、日期时间、时光胶囊、天气、音乐播放器、网站链接、社交链接、随机壁纸、PWA 和移动端适配等功能。

## 功能特性

- 加载动画与毛玻璃视觉风格
- 首页个人简介与动态欢迎语
- 一言（Hitokoto）
- 日期、时间与时光胶囊进度
- 天气显示
  - 优先显示城市级 IP 天气
  - 浏览器精确定位成功后自动覆盖为区级天气
  - 定位被拒绝或超过 15 秒自动保留城市级 IP 天气
  - 支持在 `.env` 中固定城市或区
- 音乐播放器
  - 支持网易云音乐、QQ 音乐歌单
  - 支持自动播放
  - 浏览器拦截有声自动播放时，首次点击或按键自动补播
- 网站链接与社交链接
- 本地随机壁纸与第三方壁纸源
- 壁纸、建站日期、底栏歌词、底栏模糊等个性化设置
- PWA、移动端适配与响应式布局

## 技术栈

- Vue 3
- Vite 4
- Pinia
- Element Plus
- IconPark / xicons
- Swiper
- vue3-aplayer
- vite-plugin-pwa
- Sass

## 快速开始

### 环境要求

- Node.js >= 16.16.0
- pnpm

### 安装与运行

```bash
pnpm install
cp .env.example .env
pnpm dev
```

Windows PowerShell 可以使用：

```powershell
Copy-Item .env.example .env
pnpm dev
```

### 构建

```bash
pnpm build
```

构建产物位于 `dist/`，将该目录中的文件上传到静态服务器即可。
## 配置说明

### 1. 环境变量

复制 `.env.example` 为 `.env`，然后填写自己的配置。

主要配置项：

| 变量 | 说明 |
| --- | --- |
| `VITE_SITE_NAME` | 站点名称、浏览器标题、PWA 名称 |
| `VITE_SITE_ANTHOR` | 作者名称（变量名沿用原项目拼写） |
| `VITE_SITE_KEYWORDS` | SEO 关键词 |
| `VITE_SITE_DES` | SEO 描述、PWA 描述 |
| `VITE_SITE_URL` | 站点域名，同时影响首页 Logo 文字和页脚链接 |
| `VITE_SITE_LOGO` | 网站图标 |
| `VITE_SITE_MAIN_LOGO` | 首页头像/Logo |
| `VITE_SITE_APPLE_LOGO` | Apple Touch Icon |
| `VITE_DESC_HELLO` | 默认简介第一行 |
| `VITE_DESC_TEXT` | 默认简介第二行 |
| `VITE_DESC_HELLO_OTHER` | 点击简介后显示的第一行 |
| `VITE_DESC_TEXT_OTHER` | 点击简介后显示的第二行 |
| `VITE_WEATHER_KEY` | 高德开放平台 Web 服务 Key |
| `VITE_WEATHER_CITY` | 可选，固定城市或区级 adcode |
| `VITE_SITE_START` | 建站日期，支持 `YYYY-MM-DD` 或 `YYYY` |
| `VITE_SITE_ICP` | ICP 备案号，可留空 |
| `VITE_SONG_API` | Meting API 地址 |
| `VITE_SONG_SERVER` | `netease` 或 `tencent` |
| `VITE_SONG_TYPE` | `song`、`playlist`、`album`、`search`、`artist` |
| `VITE_SONG_ID` | 歌曲、歌单、专辑或艺术家 ID，留空隐藏播放器 |

> `.env` 已被 `.gitignore` 忽略，请勿将真实天气 Key、私有 API 地址或其他敏感信息提交到 GitHub。

### 2. 社交链接

编辑 `src/assets/socialLinks.json`：

```json
{
  "name": "GitHub",
  "icon": "/images/icon/github.png",
  "tip": "去 GitHub 看看",
  "url": "https://github.com/your-name"
}
```

图标可以放在 `public/images/icon/`，也可以使用已有图标。

### 3. 网站链接

编辑 `src/assets/siteLinks.json`：

```json
{
  "icon": "Blog",
  "name": "博客",
  "link": "https://example.com"
}
```

当前 `Links.vue` 已引入以下图标：

`Blog`、`Book`、`Alipay`、`Link`、`Cloud`、`CompactDisc`、`Compass`、`Fire`、`LaptopCode`

如需其他图标，请在 `src/components/Links.vue` 中从 `@vicons/fa` 引入并加入 `siteIcon` 映射。

### 4. 背景图片

本地壁纸位于 `public/images/`，默认使用 `background1.jpg` 到 `background10.jpg`。

增加或删除图片后，请同步修改 `src/components/Background.vue` 中的随机图片数量。

### 5. 天气与定位

天气使用高德开放平台 Web 服务 API。

- `VITE_WEATHER_KEY`：填写高德 Web 服务 Key
- `VITE_WEATHER_CITY`：留空时自动定位；填写 adcode 时固定城市

自动定位流程：

1. 立即请求城市级 IP 天气并显示
2. 同时请求浏览器精确定位
3. 精确定位成功后获取区级 adcode，并用区级天气覆盖城市级结果
4. 用户拒绝授权、系统无位置服务或超过 15 秒时，保留城市级 IP 天气

由于天气 Key 会打包进前端代码，请在高德控制台配置域名白名单和调用配额。

### 6. 音乐播放器

在 `.env` 中配置：

```env
VITE_SONG_API = "https://your-meting-api.example.com/api"
VITE_SONG_SERVER = "netease"
VITE_SONG_TYPE = "playlist"
VITE_SONG_ID = "你的歌单ID"
```

项目默认支持：

- 网易云音乐：`netease`
- QQ 音乐：`tencent`

浏览器通常会限制有声自动播放。项目会优先尝试自动播放，如果被浏览器拦截，会在用户第一次点击页面或按键时自动补播。
## 目录结构

```text
.
├─ public/
│  ├─ font/                 # 字体
│  └─ images/               # 背景、图标、社交图标
├─ src/
│  ├─ api/                  # 天气、一言、音乐接口
│  ├─ assets/               # 社交链接和网站链接配置
│  ├─ components/           # 页面组件
│  ├─ store/                # Pinia 状态
│  ├─ style/                # 全局样式
│  ├─ utils/                # 时间、防抖、鼠标等工具
│  └─ views/                # 页面布局
├─ .env.example             # 环境变量模板
├─ index.html
├─ package.json
├─ vite.config.js
└─ README.md
```

## 部署

### Vercel / Cloudflare Pages

- 构建命令：`pnpm build`
- 输出目录：`dist`
- 环境变量：在平台控制台配置 `.env` 中的变量

### Nginx

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/home/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

项目目前按站点根目录部署设计。如果部署在子目录，需要同步修改 Vite 的 `base`、PWA 的 `start_url` 以及资源路径。

## 安全说明

- 不要提交 `.env`、天气 Key、私有 API 凭证或日志文件
- 高德 Key 会出现在浏览器中，请使用域名白名单和调用配额
- 公开仓库中的社交链接、邮箱、QQ 群链接等内容请自行检查
- 如启用 PWA，更新后可能需要强制刷新或等待 Service Worker 更新

## 说明与致谢

本项目基于 [imsyy/home](https://github.com/imsyy/home) 修改，原项目采用 MIT License。

感谢原项目作者及所有依赖项目作者。

## License

[MIT](./LICENSE)