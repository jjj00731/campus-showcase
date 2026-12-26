# 校园风采网站 · 源代码

## 目录结构
```
校园风采网站/
├── index.html        # 单文件站点：内联 CSS + JS，四页用页内路由切换
├── assets/           # 全部图片素材（本地相对路径引用，无外链）
│   ├── campus_aerial.jpg      首屏轮播 1 · 校园全景
│   ├── track.jpg              首屏轮播 2 · 塑胶跑道
│   ├── library_hall.jpg       首屏轮播 3 · 图书馆大厅
│   ├── teaching_building.jpg  校园风光 · 教学主楼
│   ├── tree_road.jpg          校园风光 · 林荫道
│   ├── library_read.jpg       校园风光 · 阅读区
│   ├── sports_meet.jpg        校园活动 · 运动会
│   ├── skills_contest.jpg     校园活动 · 技能大赛
│   ├── arts_festival.jpg      校园活动 · 文化艺术节
│   └── logo.png               校徽
└── README.md
```

## 本地预览
直接双击 `index.html` 用浏览器打开即可，无需服务器、无需构建。

## 页面与路由
- `#/home` 首页（轮播图 + 校园简介 + 校园风光）
- `#/about` 学校概况（办学历史 / 院系设置 / 办学特色）
- `#/activity` 校园活动（三场活动详情）
- `#/contact` 联系我们（联系方式 + 留言表单，仅前端校验）
- `#/search?q=关键词` 站内搜索（覆盖全站 19 个内容块，结果带缩略图、关键词高亮，点击跳转并定位到对应区块）

## 部署
把 `index.html` 与 `assets/` 一起上传到任意静态托管（Nginx / Apache / 对象存储静态网站 / CloudBase 静态托管 / GitHub Pages 均可），保持 `assets` 为 `index.html` 的同级子目录。

## 可自定义的位置
- 联系页的地址、电话、邮箱：搜索 `请填写学校实际地址` 等占位文案后替换
- 首屏文案：搜索 `书香校园，青春飞扬`、`阳光运动，健康成长`、`勤学善思，知行合一`
- 主题色：`#1f4e79`（主蓝）、`#ffd166`（点缀黄）
