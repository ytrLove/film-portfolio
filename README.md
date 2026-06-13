# 影视作品集网站

一个具有电影感的个人影视作品展示网站，采用暗色主题设计，适合导演、摄影师、视频创作者展示作品集。

## 特性

- 🎬 电影感暗色主题设计
- 📱 完全响应式布局
- 🎥 视频作品网格展示
- 🔍 作品分类筛选功能
- ✨ 流畅的动画效果
- 📝 联系表单
- 🎯 优雅的用户体验

## 技术栈

- HTML5
- CSS3 (CSS Variables, Grid, Flexbox)
- JavaScript (ES6+)
- 响应式设计

## 快速开始

1. 克隆仓库
```bash
git clone https://github.com/yourusername/film-portfolio.git
```

2. 进入项目目录
```bash
cd film-portfolio
```

3. 用浏览器打开 `index.html` 文件

## 自定义

### 修改作品数据
在 `index.html` 文件中找到 `.work-card` 元素，修改以下内容：
- 图片 URL
- 作品标题
- 作品描述
- 分类标签
- 年份和时长

### 修改个人信息
- 联系方式：修改 `.contact-details` 部分
- 关于我：修改 `.about-text` 部分
- 社交链接：修改 `.social-links` 部分

### 修改颜色主题
在 `styles.css` 文件中修改 CSS 变量：
```css
:root {
    --color-accent: #e50914;  /* 主题色 */
    --color-bg: #0a0a0a;      /* 背景色 */
    /* ... */
}
```

## 浏览器支持

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)

## 许可证

MIT License