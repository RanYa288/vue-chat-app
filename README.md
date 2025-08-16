# Vue在线聊天网站

一个基于Vue 3的现代化在线聊天应用，提供实时聊天功能和优雅的用户界面。

## 功能特性

- 🚀 基于Vue 3 + Vite构建
- 💬 实时聊天功能
- 👥 在线用户列表
- 📱 响应式设计，支持移动端
- 🎨 现代化UI设计
- 🔐 用户身份验证
- ⚡ 快速开发和热重载

## 技术栈

- **前端框架**: Vue 3
- **构建工具**: Vite
- **路由**: Vue Router 4
- **样式**: CSS3 + Flexbox
- **开发语言**: JavaScript ES6+

## 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

应用将在 `http://localhost:3000` 启动

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 项目结构

```
vue-chat-app/
├── public/                 # 静态资源
├── src/                   # 源代码
│   ├── components/        # Vue组件
│   │   ├── Login.vue     # 登录组件
│   │   └── ChatRoom.vue  # 聊天室组件
│   ├── App.vue           # 根组件
│   └── main.js           # 应用入口
├── index.html            # HTML模板
├── package.json          # 项目配置
├── vite.config.js        # Vite配置
└── README.md            # 项目说明
```

## 使用说明

1. **登录**: 在登录页面输入用户名（2-20个字符）
2. **聊天**: 进入聊天室后可以发送和接收消息
3. **用户列表**: 查看当前在线用户
4. **退出**: 点击右上角退出按钮返回登录页

## 主要组件

### Login.vue
- 用户登录界面
- 用户名验证
- 本地存储用户信息

### ChatRoom.vue
- 聊天主界面
- 消息发送和显示
- 在线用户管理
- 实时消息更新

## 开发说明

- 项目使用Vue 3 Composition API
- 支持热重载开发
- 包含完整的错误处理
- 响应式设计适配各种屏幕尺寸

## 浏览器支持

- Chrome >= 87
- Firefox >= 78
- Safari >= 14
- Edge >= 88

## 许可证

MIT License# vue-chat-app
