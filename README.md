# 个人作品集 · GitHub Pages

线上地址：https://ppo729.github.io/

纯静态站点：HTML + CSS + 少量 JS，无框架、无构建步骤，推送即上线。

## 本地预览

直接双击 `index.html`，或在目录里执行：

```powershell
python -m http.server 8000
# 打开 http://localhost:8000
```

## 发布到 GitHub Pages

1. 在 GitHub 新建仓库，命名 `<你的用户名>.github.io`（这样地址最短）
2. 关联并推送：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

3. 仓库 Settings → Pages → Source 选 `Deploy from a branch` → `main` / `/ (root)` → Save
4. 1–2 分钟后访问 `https://<你的用户名>.github.io/`

## 需要改的地方

| 位置 | 内容 |
|---|---|
| `index.html` `<title>` / `.hero__title` | 你的名字 |
| `index.html` `.hero__desc` | 一句话介绍 |
| `index.html` 各 `card` | 项目名、分类、年份、链接 |
| `index.html` `.about__text` | 自我介绍 |
| `index.html` `.contact__mail` | 邮箱 |
| `index.html` `.contact__links` | 社交主页 |
| `assets/css/style.css` `:root` | 配色（`--accent` 是主色） |

作品缩略图目前是纯 CSS 画的占位图形，换成自己的图时，把 `.art` 换成 `<img>` 即可。

## 目录

```
.
├── index.html
├── assets/
│   ├── css/style.css
│   └── js/main.js
├── .nojekyll
└── README.md
```
