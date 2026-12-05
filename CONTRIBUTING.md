# 贡献指南

感谢你对「小吾的笔记 · Flatnotes 中文版」的关注。

## 项目原则

这是一个**简约实用**的笔记应用：内容优先、没有文件夹和笔记本的概念、笔记就是一堆 Markdown 文件。保持简单，拒绝功能膨胀。

## 怎么参与

- **报 bug**：清晰、可复现的 bug 报告最有帮助，请附上复现步骤、期望结果和实际结果。
- **提建议**：界面、手机体验、搜索、置顶等方面的改进建议都欢迎。
- **提 PR**：小步修改优先；大改动请先开 Issue 讨论，确认方向再动手。

## 开发

```shell
npm ci        # 安装前端依赖
npm run build # 构建前端到 client/dist

# 后端（项目根目录，需要 Python 3.12+）
FLATNOTES_PATH=./data FLATNOTES_AUTH_TYPE=none \
  python -m uvicorn main:app --app-dir server --host 127.0.0.1 --port 8080
```

后端依赖见 `pyproject.toml`（FastAPI、Whoosh 等）。

谢谢你的参与。
