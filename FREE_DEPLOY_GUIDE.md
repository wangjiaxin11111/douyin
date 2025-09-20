# 免费服务器部署指南

## 🎯 推荐方案（按优先级排序）

### 1. Netlify（最推荐）⭐⭐⭐⭐⭐
**为什么选择Netlify：**
- ✅ 100GB 免费带宽/月
- ✅ 支持大文件（视频文件）
- ✅ 自动部署
- ✅ 全球CDN
- ✅ 自定义域名
- ✅ 表单处理

**部署步骤：**
1. 访问 [netlify.com](https://netlify.com) 注册账号
2. 连接你的GitHub仓库
3. 设置构建命令：`npm run build`
4. 设置发布目录：`dist`
5. 点击部署

**一键部署按钮：**
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/your-username/douyin)

### 2. Vercel（次推荐）⭐⭐⭐⭐
**为什么选择Vercel：**
- ✅ 100GB 免费带宽/月
- ✅ 极快的部署速度
- ✅ 自动HTTPS
- ✅ 边缘函数支持

**部署步骤：**
1. 访问 [vercel.com](https://vercel.com) 注册账号
2. 导入GitHub项目
3. 自动检测Vue项目配置
4. 一键部署

### 3. GitHub Pages（适合开源项目）⭐⭐⭐
**为什么选择GitHub Pages：**
- ✅ 完全免费
- ✅ 与GitHub集成
- ✅ 自定义域名
- ❌ 不支持服务端功能

**部署步骤：**
1. 在GitHub仓库设置中启用Pages
2. 选择部署分支：`gh-pages`
3. 使用GitHub Actions自动部署

### 4. Surge.sh（简单快速）⭐⭐⭐
**为什么选择Surge：**
- ✅ 极简部署
- ✅ 命令行工具
- ✅ 免费SSL

**部署步骤：**
```bash
npm install -g surge
npm run build
cd dist
surge
```

## 🚀 快速部署方案

### 方案A：Netlify拖拽部署（最简单）

1. **构建项目**
   ```bash
   npm install
   npm run build
   ```

2. **准备视频文件**
   - 将视频文件放入 `public/videos/` 目录
   - 确保文件名与JSON数据中的路径匹配

3. **拖拽部署**
   - 访问 [netlify.com/drop](https://app.netlify.com/drop)
   - 将 `dist` 文件夹拖拽到页面
   - 获得临时域名

### 方案B：GitHub + Netlify自动部署

1. **推送代码到GitHub**
   ```bash
   git add .
   git commit -m "准备部署"
   git push origin main
   ```

2. **连接Netlify**
   - 登录Netlify
   - 点击"New site from Git"
   - 选择GitHub仓库
   - 设置构建配置：
     - Build command: `npm run build`
     - Publish directory: `dist`

3. **自动部署**
   - 每次推送代码都会自动部署
   - 获得永久域名

## 📁 视频文件处理

### 视频文件要求
- **格式**: MP4 (H.264编码)
- **大小**: 建议单个文件 < 50MB
- **命名**: 使用有意义的名称，如 `hsh_video1.mp4`

### 视频优化工具
```bash
# 安装ffmpeg (Windows)
# 下载: https://ffmpeg.org/download.html

# 压缩视频
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -c:a aac -b:a 128k output.mp4

# 调整分辨率
ffmpeg -i input.mp4 -vf scale=1080:1920 output.mp4
```

## 🔧 部署前检查清单

### 1. 代码检查
- [ ] 视频文件路径正确
- [ ] 所有依赖已安装
- [ ] 构建无错误
- [ ] 本地测试正常

### 2. 文件准备
- [ ] 视频文件已放入 `public/videos/`
- [ ] 图片文件已放入 `public/images/`
- [ ] JSON数据文件完整

### 3. 配置检查
- [ ] `netlify.toml` 配置正确
- [ ] `vercel.json` 配置正确
- [ ] 环境变量设置

## 🌐 自定义域名设置

### Netlify域名设置
1. 在Netlify控制台选择你的站点
2. 点击 "Domain settings"
3. 添加自定义域名
4. 配置DNS记录：
   ```
   CNAME www your-site.netlify.app
   A @ 75.2.60.5
   ```

### 免费域名获取
- [Freenom](https://freenom.com) - 免费.tk/.ml域名
- [Namecheap](https://namecheap.com) - 便宜域名
- [Cloudflare](https://cloudflare.com) - 免费DNS

## 📊 性能优化

### 1. 图片优化
```bash
# 使用imagemin压缩图片
npm install -g imagemin-cli
imagemin public/images/* --out-dir=public/images/optimized
```

### 2. 视频优化
- 使用H.264编码
- 设置合适的比特率
- 启用视频预加载

### 3. CDN配置
- 启用Gzip压缩
- 设置缓存策略
- 使用HTTP/2

## 🛠️ 故障排除

### 常见问题

**1. 视频无法播放**
```bash
# 检查文件路径
ls -la public/videos/

# 检查MIME类型
curl -I https://your-site.com/videos/video.mp4
```

**2. 页面空白**
- 检查浏览器控制台错误
- 确认资源路径正确
- 检查服务器配置

**3. 构建失败**
```bash
# 清理缓存
rm -rf node_modules
rm -rf dist
npm install
npm run build
```

## 📱 移动端优化

### 响应式设计
- 确保视频在移动端正常显示
- 优化触摸交互
- 设置合适的viewport

### 性能优化
- 启用视频懒加载
- 使用适当的视频分辨率
- 优化加载时间

## 🔒 安全设置

### HTTPS配置
- 所有免费平台都提供免费SSL
- 强制HTTPS重定向
- 设置安全头

### 内容安全策略
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               media-src 'self' *.netlify.app;">
```

## 📈 监控和分析

### 免费监控工具
- [Google Analytics](https://analytics.google.com) - 网站分析
- [UptimeRobot](https://uptimerobot.com) - 网站监控
- [PageSpeed Insights](https://pagespeed.web.dev) - 性能分析

## 🎉 部署完成后的步骤

1. **测试网站功能**
   - 检查所有页面是否正常
   - 测试视频播放
   - 验证移动端显示

2. **设置监控**
   - 配置网站监控
   - 设置性能分析
   - 启用错误追踪

3. **SEO优化**
   - 设置meta标签
   - 配置sitemap
   - 提交搜索引擎

## 💡 进阶技巧

### 1. 自动化部署
使用GitHub Actions实现自动部署：
```yaml
name: Deploy to Netlify
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build
      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v1.2
        with:
          publish-dir: './dist'
          production-branch: main
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

### 2. 多环境部署
- 开发环境：`dev.your-site.com`
- 测试环境：`staging.your-site.com`
- 生产环境：`your-site.com`

## 📞 获取帮助

如果遇到问题：
1. 查看本文档的故障排除部分
2. 检查项目GitHub Issues
3. 在相关平台社区寻求帮助
4. 提交新的Issue描述问题

---

**推荐部署顺序：**
1. 先尝试Netlify拖拽部署（最快）
2. 然后设置GitHub自动部署（最稳定）
3. 最后配置自定义域名（最专业）
