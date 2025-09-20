# 视频文件上传指南

## 📁 视频文件准备

### 1. 文件格式要求
- **推荐格式**: MP4 (H.264编码)
- **其他支持**: WebM, MOV
- **分辨率**: 1080x1920 (竖屏) 或 1920x1080 (横屏)
- **文件大小**: 建议单个文件 < 50MB

### 2. 文件命名规范
根据你的JSON数据，视频文件应该命名为：
- `hsh_video1.mp4`
- `hsh_video2.mp4` 
- `hsh_video3.mp4`

### 3. 文件位置
将视频文件放入：`public/videos/` 目录

## 🎬 视频优化

### 使用FFmpeg压缩视频

**Windows用户：**
1. 下载FFmpeg: https://ffmpeg.org/download.html
2. 解压到任意目录
3. 将FFmpeg添加到系统PATH

**压缩命令：**
```bash
# 基本压缩
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -c:a aac -b:a 128k output.mp4

# 调整分辨率
ffmpeg -i input.mp4 -vf scale=1080:1920 output.mp4

# 同时压缩和调整分辨率
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -vf scale=1080:1920 -c:a aac -b:a 128k output.mp4
```

**参数说明：**
- `-crf 28`: 压缩质量 (18-28，数值越小质量越好)
- `-b:a 128k`: 音频比特率
- `-vf scale=1080:1920`: 调整分辨率

## 📤 上传步骤

### 方法1：直接复制文件
1. 将优化后的视频文件复制到 `public/videos/` 目录
2. 确保文件名与JSON数据中的路径匹配
3. 运行构建命令：`npm run build`

### 方法2：使用脚本批量处理
```bash
# 运行转换脚本
node scripts/convert-to-local-videos.js
```

## 🔍 验证上传

### 检查文件是否存在
```bash
# Windows
dir public\videos

# Linux/Mac
ls -la public/videos/
```

### 检查文件大小
```bash
# Windows
dir public\videos /s

# Linux/Mac
du -sh public/videos/*
```

## 🚀 部署到服务器

### 1. 构建项目
```bash
npm run build
```

### 2. 上传到免费服务器

**Netlify部署：**
1. 访问 https://app.netlify.com/drop
2. 将 `dist` 文件夹拖拽到页面
3. 等待部署完成

**Vercel部署：**
1. 访问 https://vercel.com
2. 导入GitHub项目
3. 自动部署

## ⚠️ 注意事项

### 1. 文件大小限制
- **Netlify**: 100GB/月带宽
- **Vercel**: 100GB/月带宽
- **GitHub Pages**: 1GB仓库限制

### 2. 加载速度优化
- 压缩视频文件
- 使用适当的视频分辨率
- 启用视频预加载

### 3. 浏览器兼容性
- MP4格式兼容性最好
- 建议使用H.264编码
- 避免使用过新的编码格式

## 🛠️ 故障排除

### 视频无法播放
1. 检查文件路径是否正确
2. 确认视频格式是否被浏览器支持
3. 检查文件是否损坏

### 加载速度慢
1. 压缩视频文件
2. 使用CDN加速
3. 启用HTTP/2

### 文件上传失败
1. 检查文件大小是否超限
2. 确认网络连接正常
3. 尝试分批上传

## 📊 性能监控

### 使用工具检查
- [PageSpeed Insights](https://pagespeed.web.dev)
- [GTmetrix](https://gtmetrix.com)
- 浏览器开发者工具

### 优化建议
- 视频文件 < 10MB
- 启用视频懒加载
- 使用适当的视频分辨率
- 设置合适的缓存策略

## 🎯 最佳实践

1. **视频预处理**
   - 统一视频格式和分辨率
   - 压缩文件大小
   - 添加适当的元数据

2. **文件管理**
   - 使用有意义的文件名
   - 保持文件结构清晰
   - 定期清理无用文件

3. **性能优化**
   - 使用CDN加速
   - 启用Gzip压缩
   - 设置缓存策略

4. **用户体验**
   - 添加加载提示
   - 提供视频预览
   - 支持多种播放控制

---

**快速开始：**
1. 将视频文件放入 `public/videos/` 目录
2. 运行 `npm run build`
3. 访问 https://app.netlify.com/drop 部署
4. 获得免费域名
