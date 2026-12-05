# 小吾的笔记 · Flatnotes 中文版

> **正在持续更新中**

无数据库的 Markdown 笔记本：笔记就是一堆 Markdown 文件，没有数据库、没有私有格式，随时可以把文件拿走换别的工具用。本项目是 [dullage/flatnotes](https://github.com/dullage/flatnotes) v5.5.5 的中文二开版（MIT 协议）。

## 这次改了什么（二开内容）

- **默认中文**：界面、按钮、提示、登录、编辑器工具栏全部中文；编辑器支持中文界面。
- **手机优先**：390px 宽度实测无横向溢出，大按钮、大圆角、留白干净；PWA 保留，可安装到手机桌面离线打开。
- **视觉重做**：2025–2026 国内现代简约风——暖纸白 + 墨色 + 松绿，大圆角、干净留白，和原版完全不一样，简约实用。
- **置顶笔记（新功能）**：笔记页或搜索结果里点「置顶」，这篇笔记会一直排在首页和搜索结果的最前面；再点一次取消置顶。置顶状态存在笔记目录下的 `.flatnotes-pinned.json` 里，换机器拷走数据目录也不会丢。
- **删得干净**：去掉了演示站、推广链接、赞助、打赏入口和原作者联系方式。

## 功能

- 手机优先的响应式界面，可安装为 PWA
- Markdown / 所见即所得两种编辑模式，支持中文编辑器界面
- 全文搜索（标题、内容、`#标签`），按 `/` 随时唤出搜索
- 笔记标签、Wikilink（`[[另一篇笔记]]`）
- 置顶笔记，首页快捷入口可自定义
- 浅色 / 深色主题
- 多种登录方式：无密码、只读、用户名密码、两步验证
- REST API，可上传附件（图片等）
- 笔记就是 `.md` 文件：可直接在数据目录外增删改，搜索索引会自动同步

## 设计原则

- 笔记内容优先，界面干净简单，没有文件夹、笔记本这些概念。
- 不绑架笔记：没有数据库，没有私有格式。
- 只缓存搜索索引，每次搜索时增量同步。

## 快速开始

### Docker（推荐）

```shell
docker run -d \
  -e "PUID=1000" \
  -e "PGID=1000" \
  -e "FLATNOTES_AUTH_TYPE=password" \
  -e "FLATNOTES_USERNAME=user" \
  -e 'FLATNOTES_PASSWORD=changeMe!' \
  -e "FLATNOTES_SECRET_KEY=aLongRandomSeriesOfCharacters" \
  -v "$(pwd)/data:/data" \
  -p "8080:8080" \
  xiaowucom/flatnotes-cn:latest
```

Docker Compose：

```yaml
services:
  flatnotes-cn:
    container_name: flatnotes-cn
    image: xiaowucom/flatnotes-cn:latest
    environment:
      PUID: 1000
      PGID: 1000
      FLATNOTES_AUTH_TYPE: "password"
      FLATNOTES_USERNAME: "user"
      FLATNOTES_PASSWORD: "changeMe!"
      FLATNOTES_SECRET_KEY: "aLongRandomSeriesOfCharacters"
    volumes:
      - "./data:/data"
    ports:
      - "8080:8080"
    restart: unless-stopped
```

### 不用 Docker（直接跑）

需要 Python 3.12+ 和 Node.js 20+：

```shell
# 前端
npm ci && npm run build

# 后端（在项目根目录）
FLATNOTES_PATH=./data FLATNOTES_AUTH_TYPE=none \
  python -m uvicorn main:app --app-dir server --host 127.0.0.1 --port 8080
```

### 常用环境变量

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `FLATNOTES_PATH` | 笔记（`.md` 文件）存放目录 | 必填 |
| `FLATNOTES_AUTH_TYPE` | `none` / `read_only` / `password` / `totp` | `password` |
| `FLATNOTES_USERNAME` | 登录用户名 | — |
| `FLATNOTES_PASSWORD` | 登录密码 | — |
| `FLATNOTES_SECRET_KEY` | 会话密钥，请用一长串随机字符 | — |
| `FLATNOTES_PORT` / `FLATNOTES_HOST` | 监听端口 / 地址 | `8080` / `0.0.0.0` |
| `FLATNOTES_PATH_PREFIX` | 反代子路径，例如 `/notes` | 为空 |
| `FLATNOTES_QUICK_ACCESS_HIDE` | 隐藏首页快捷入口 | `false` |
| `FLATNOTES_QUICK_ACCESS_TITLE` | 首页快捷入口标题 | `最近更新` |
| `FLATNOTES_QUICK_ACCESS_TERM` | 首页快捷入口搜索词 | `*` |
| `FLATNOTES_QUICK_ACCESS_SORT` | 首页排序：`score` / `title` / `lastModified` | `lastModified` |
| `FLATNOTES_QUICK_ACCESS_LIMIT` | 首页快捷入口显示条数 | `4` |

打开 `http://127.0.0.1:8080` 就能用。数据都在 `FLATNOTES_PATH` 目录里，备份整个目录即可。

## 贡献

欢迎提 Issue 反馈 bug 和建议，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢

- 上游项目 [dullage/flatnotes](https://github.com/dullage/flatnotes)（MIT）
- [Whoosh](https://whoosh.readthedocs.io/en/latest/intro.html) —— 纯 Python 全文搜索引擎
- [TOAST UI Editor](https://ui.toast.com/tui-editor) —— Markdown / 所见即所得编辑器

## 协议

MIT，见 [LICENSE](LICENSE)。
