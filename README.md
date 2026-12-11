# Raina’s Garden · 个人作品集网站

静态单页作品集，采用日系森林场景：小屋对应自我简介，树木对应学习经历，花丛对应实习经历，枝头果实对应文字作品与独立网站。页面平时只展示风景，光标悬停在景物上显示介绍；点击小屋、树木或花丛打开详情弹窗，果实点击跳转对应作品链接。

## 技术栈

- 原生 HTML / CSS / JavaScript
- 无构建步骤、无第三方框架
- 可直接部署到 GitHub Pages、Vercel 或任意静态托管

## 目录结构

```
portfolio-site/
├── index.html          # 页面结构、样式与交互脚本
├── assets/
│   ├── bg-scene.jpg     # 森林场景背景原画
│   └── girl-back2.png  # 前景路中央的女孩背影立绘
└── README.md
```

## 本地预览

直接用浏览器打开 `index.html`，或在目录下启动本地服务：

```bash
python3 -m http.server 8080
```

访问 `http://localhost:8080`。

## 待补充内容

- 两段学习经历的院校、专业、起止时间与成果
- 其余两段实习的公司、岗位、时间、职责与代表项目
- 文稿、公众号、小红书作品标题、简介与真实链接
- 个人联系方式（邮箱、社交账号）
- Personal Booking 网站的正式部署地址

作品链接在 `index.html` 底部 `WORKS` 数组中维护；经历详情在 `NODES` 对象中维护。

## GitHub Pages 部署

1. 将 `portfolio-site` 目录内文件推送到 GitHub 仓库 `main` 分支。
2. 仓库 Settings → Pages → Build and deployment → Source 选择 `Deploy from a branch`。
3. Branch 选择 `main`，目录选择 `/ (root)`，保存后即可通过仓库 Pages 地址访问。
