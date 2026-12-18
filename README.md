# UI Playground

静态 UI Demo 展示仓库：纯 HTML/CSS/JS，无框架、无构建、无外部依赖，GitHub Pages 直接托管。

## 目录结构

```
ui-playground/
├── index.html                    # Demo 导航首页
├── llms.txt                      # 给 AI 的读取索引
├── demos/
│   └── reeltrac/                 # Demo：丽踪 Reeltrac 用户端 UI
│       ├── index.html            # 五版总览（原始单文件，未修改）
│       ├── versions/             # 五套方案各自的独立页面
│       ├── DESIGN.md             # 静态设计说明（给人 / AI 读）
│       └── screenshots/          # 截图
├── .nojekyll                     # 让 GitHub Pages 原样发布静态文件
└── .gitignore
```

## Demo 列表

| Demo | 说明 | 入口 |
| --- | --- | --- |
| 丽踪 Reeltrac · 用户端 UI | 同一套页面结构的五套视觉方案：v2 现有深色（基准）、v3A 浅色日常、v3B 红黑竞技、v3C 极简高对比、v3D 杂志大图 | [demos/reeltrac/](demos/reeltrac/) |

## 本地预览

```bash
python -m http.server 8765 --directory .
# 打开 http://localhost:8765/
```

也可以直接双击 `index.html` 用浏览器打开（所有页面均无外部依赖）。

## 新增一个 Demo

1. 新建 `demos/<slug>/`，放入 `index.html`（必须自包含：CSS/JS/图片全部内联，不引用外链资源）。
2. 需要时补充 `DESIGN.md`、`versions/`、`screenshots/`。
3. 在根目录 `index.html` 里复制一个 `<section class="demo">` 卡片，改标题和链接。
4. 更新本 README 的 Demo 列表和根目录 `llms.txt`。

## 约定

- 不提交公司完整项目、真实用户数据、密钥、内部接口地址。
- 演示数据一律使用虚构内容。
- 页面只使用相对路径，保证在 GitHub Pages 子路径（`/<repo>/`）下正常访问。

## 部署

GitHub Pages 从 `main` 分支根目录发布（仓库 Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`）。
`.nojekyll` 已存在，文件名含下划线或以点开头的资源不会被 Jekyll 忽略。
