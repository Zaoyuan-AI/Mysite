# 煜坤命理 - 网站维护指南

## 文件结构

```
个人网站/
├── index.html          # 主页面（单文件，包含全部内容）
├── assets/
│   ├── favicon.svg     # 网站图标
│   └── images/
│       ├── qrcode.jpg  # 微信二维码（待添加）
│       ├── avatar.jpg  # 个人头像（待添加）
│       └── sample/     # 命书样例截图（可选）
└── README.md           # 本文件
```

## 快速修改指南

### 修改微信号
搜索 `微信号：待填写` 替换为你的微信号。

### 更换头像
1. 将头像图片放入 `assets/images/avatar.jpg`
2. 在 index.html 中搜索 `<!-- <img src="assets/images/avatar.jpg" alt="煜坤"> -->`
3. 取消注释，删除上一行的 `<span>头像</span>`

### 更换微信二维码
1. 将二维码图片放入 `assets/images/qrcode.jpg`
2. 在 index.html 中搜索 `<!-- <img src="assets/images/qrcode.jpg" alt="微信二维码"> -->`
3. 取消注释，删除上一行的 `微信二维码` 文字

### 修改数据数字
搜索以下数字并替换：
- `1000+` → 你的实际验证命例数量
- `50+` → 你的AI提示词迭代轮数

### 填写等级体系
搜索 `待填写` 替换为你的人生等级和财富等级的名称与描述。

### 添加用户案例
搜索 `用户案例将在服务上线后陆续添加`，替换为实际案例。

## 部署方式

本网站为纯静态文件，可部署到任意托管服务：

1. **GitHub Pages**：推送到 GitHub 仓库，开启 Pages 功能
2. **CloudStudio**：使用 WorkBuddy 内置部署工具
3. **任何静态托管**：上传 index.html 和 assets 文件夹即可
