# domopy.github.io

这是裴阳的 GitHub Pages 个人主页项目，用于展示个人简介、教育经历、实习经历、代表项目、重点奖项与技术栈。

## 页面定位

该主页定位为：

- 在线简历
- 机器人 / 嵌入式 / 规划控制方向作品集
- GitHub 项目入口
- 简历投递时的补充展示页面

## 目录结构

```text
domopy.github.io/
├── index.html
├── style.css
├── assets/
│   └── resume.docx
└── README.md
```

## 部署方法

1. 在 GitHub 新建仓库，仓库名必须是：

```text
domopy.github.io
```

2. 将本项目所有文件上传到仓库根目录。

3. 进入仓库：

```text
Settings -> Pages
```

4. 发布源选择：

```text
Deploy from a branch
Branch: main
Folder: /root
```

5. 稍等片刻后访问：

```text
https://domopy.github.io
```

## 后续建议

- 将 `assets/resume.docx` 替换为自己的 PDF 简历，并把 `index.html` 中的下载链接改成 `assets/resume.pdf`。
- 如果不想公开手机号，可以只保留邮箱和 GitHub。
- 后续可以给每个项目单独建立详情页，例如：
  - `projects/agv.html`
  - `projects/wheel-legged-robot.html`
  - `projects/llm-rl-arm.html`
- 如果有项目视频，可以放到 Bilibili、YouTube 或 GitHub Release，再在主页项目卡片中加入链接。
