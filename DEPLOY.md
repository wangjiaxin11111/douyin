# 抖音项目部署指南

## 部署方式选择

本项目支持多种部署方式，你可以根据需求选择：

### 1. Netlify 部署（推荐）
- **优点**: 免费、自动部署、CDN加速、支持大文件
- **适用**: 个人项目、演示网站
- **限制**: 免费版有带宽限制

### 2. Vercel 部署
- **优点**: 免费、快速部署、全球CDN
- **适用**: 中小型项目
- **限制**: 免费版有函数执行时间限制

### 3. GitHub Pages 部署
- **优点**: 免费、与GitHub集成
- **适用**: 开源项目、文档网站
- **限制**: 不支持服务端功能

### 4. Docker 部署
- **优点**: 环境一致、易于扩展
- **适用**: 生产环境、私有服务器

### 5. 传统服务器部署
- **优点**: 完全控制、无限制
- **适用**: 企业级应用、高流量网站

## 部署步骤

### Netlify 部署

1. **准备视频文件**
   ```bash
   # 将视频文件放入 public/videos/ 目录
   # 文件名格式: hsh_video1.mp4, hsh_video2.mp4 等
   ```

2. **构建项目**
   ```bash
   npm run build
   ```

3. **部署到Netlify**
   - 方法1: 拖拽 `dist` 文件夹到 [Netlify](https://app.netlify.com/)
   - 方法2: 连接GitHub仓库自动部署
   - 方法3: 使用Netlify CLI
     ```bash
     npm install -g netlify-cli
     netlify deploy --prod --dir=dist
     ```

### Vercel 部署

1. **安装Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **部署**
   ```bash
   vercel --prod
   ```

### GitHub Pages 部署

1. **构建项目**
   ```bash
   npm run build-gp-pages
   ```

2. **推送到GitHub**
   ```bash
   git add .
   git commit -m "deploy: 部署到GitHub Pages"
   git push origin master
   ```

### Docker 部署

1. **构建Docker镜像**
   ```bash
   docker build -t douyin-vue .
   ```

2. **运行容器**
   ```bash
   docker run -d -p 80:80 douyin-vue
   ```

### 传统服务器部署

1. **上传文件**
   ```bash
   # 使用scp上传
   scp -r dist/* user@server:/var/www/html/
   
   # 或使用rsync
   rsync -avz dist/ user@server:/var/www/html/
   ```

2. **配置Nginx**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       root /var/www/html;
       index index.html;
       
       # 支持视频文件
       location ~* \.(mp4|webm|mov)$ {
           expires 1y;
           add_header Cache-Control "public, immutable";
       }
       
       # SPA路由支持
       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   ```

## 视频文件处理

### 视频文件要求
- **格式**: MP4 (推荐H.264编码)
- **分辨率**: 1080x1920 (竖屏) 或 1920x1080 (横屏)
- **大小**: 建议单个文件不超过50MB
- **命名**: 使用有意义的文件名，如 `hsh_video1.mp4`

### 视频优化
```bash
# 使用ffmpeg压缩视频
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -c:a aac -b:a 128k output.mp4

# 调整分辨率
ffmpeg -i input.mp4 -vf scale=1080:1920 output.mp4
```

## 环境变量配置

创建 `.env.production` 文件：
```env
VITE_ENV=PROD
VITE_BASE_URL=https://your-domain.com
```

## 常见问题

### 1. 视频无法播放
- 检查视频文件路径是否正确
- 确认视频格式是否被浏览器支持
- 检查服务器是否正确配置了MIME类型

### 2. 部署后页面空白
- 检查控制台错误信息
- 确认资源路径是否正确
- 检查服务器配置是否支持SPA路由

### 3. 视频加载缓慢
- 使用CDN加速
- 压缩视频文件
- 启用HTTP/2

## 性能优化建议

1. **视频优化**
   - 使用适当的视频编码
   - 启用视频预加载
   - 实现视频懒加载

2. **CDN配置**
   - 配置视频文件CDN
   - 启用Gzip压缩
   - 设置合适的缓存策略

3. **监控**
   - 监控网站性能
   - 跟踪视频播放统计
   - 设置错误告警

## 联系支持

如果遇到部署问题，请：
1. 检查本文档的常见问题部分
2. 查看项目GitHub Issues
3. 提交新的Issue描述问题
