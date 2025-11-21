# 小学生奖励日历

一个专为小学生设计的H5日历奖励应用，帮助家长记录孩子的日常表现并设置奖励机制。

## 功能特点

- 📅 **智能日历**: 只能评价当天，防止评价过去或未来的日期
- ⭐ **多元评价**: 支持五角星、三角星、大叉三种评价方式
- 🎯 **奖励机制**: 五角星满5个、三角星满10个触发奖励提醒
- 💾 **本地存储**: 数据保存在浏览器本地，无需服务器
- 📱 **响应式设计**: 完美适配手机和平板设备
- 🚀 **易于部署**: 可直接部署到GitHub Pages

## 技术栈

- Vue 3
- Vite
- 原生JavaScript
- CSS3

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 构建部署

```bash
npm run build
```

### 部署到GitHub Pages

```bash
npm run deploy
```

## 使用说明

1. **选择日期**: 点击日历中的日期（只能选择今天）
2. **进行评价**: 根据孩子的表现选择相应的评价图标
   - ⭐ 五角星：优秀表现
   - 🔺 三角星：良好表现  
   - ❌ 大叉：需要改进
3. **查看统计**: 底部实时显示本月各类评价的统计数量
4. **领取奖励**: 当达到奖励条件时，会显示可领奖励的徽章

## 奖励规则

- ⭐ 五角星：满5个可领奖励
- 🔺 三角星：满10个可领奖励
- ❌ 大叉：仅作统计，不设奖励

## 项目结构

```
reward-h5/
├── src/
│   ├── App.vue          # 主应用组件
│   └── main.js          # 应用入口
├── index.html           # HTML模板
├── package.json         # 项目配置
├── vite.config.js       # Vite配置
└── README.md           # 项目说明
```

## 部署说明

### Gitee Pages部署

✅ **当前部署地址**：https://eplayer.gitee.io/reward

### 手动部署步骤

1. 运行`npm run build`构建项目
2. 将`dist`目录中的文件部署到任何静态文件服务器
3. 或者使用以下命令直接部署到gh-pages分支：

```bash
# 构建项目
npm run build

# 创建并切换到gh-pages分支
git checkout --orphan gh-pages

# 复制构建文件到根目录
cp -r dist/* . && rm -rf dist

# 提交并推送
git add .
git commit -m "deploy: 部署到Pages"
git push origin gh-pages

# 切换回main分支
git checkout main
git clean -fd
```

### 配置说明

- `vite.config.js`中的`base`需要设置为你的仓库名称
- `package.json`中的`homepage`需要设置为正确的Pages地址

## 浏览器兼容性

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## 未来计划

- [ ] 接入DeepSeek AI进行智能评价建议
- [ ] 添加更多评价类型
- [ ] 支持多孩子管理
- [ ] 添加奖励兑换功能
- [ ] 数据导出功能

## 许可证

MIT License