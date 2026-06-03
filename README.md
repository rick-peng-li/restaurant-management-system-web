# 餐厅管理系统 (Restaurant Management System)

> **项目 Git 地址**: `git@github.com:xxx/restaurant-management-system-web.git`

## 项目简介

这是一个基于 MERN 技术栈开发的餐厅管理系统，旨在为餐厅提供全面的数字化管理解决方案。系统支持用户在线预订餐桌、点餐、支付，同时提供完善的后台管理功能。

## 功能特性

### 用户功能
- **餐桌预订**: 用户可以浏览可用餐桌、预订餐桌并管理预订状态
- **在线点餐**: 顾客可以查看菜品、添加到购物车、选择数量并下单
- **在线支付**: 集成支付网关，支持安全的在线支付
- **订单历史**: 用户可以查看历史订单并支持重新下单
- **评价反馈**: 顾客可以对菜品和服务进行评价和反馈

### 管理员功能
- **菜品管理**: 对菜品进行增删改查操作
- **订单管理**: 查看和管理顾客订单，更新订单状态
- **报表生成**: 基于订单数据生成营收等统计报表
- **用户管理**: 管理用户信息和权限

## 技术架构

### 前端技术栈
- **框架**: React.js 18.x
- **路由**: React Router DOM
- **UI 样式**: Bootstrap 5 + CSS
- **图标**: Bootstrap Icons
- **HTTP 客户端**: Axios
- **状态管理**: React Hooks
- **PDF 预览**: react-pdf

### 后端技术栈
- **框架**: Node.js + Express.js
- **数据库**: MongoDB (Mongoose ODM)
- **身份认证**: JWT (JSON Web Tokens)
- **密码加密**: bcrypt
- **文件上传**: Multer + Cloudinary
- **跨域处理**: CORS

### 项目结构
```
restaurant-management-system-web/
├── frontend/              # 前端应用
│   ├── public/           # 静态资源
│   ├── src/              # 源代码
│   │   ├── components/   # 公共组件
│   │   └── AdminFunctions/ # 管理员功能组件
│   └── package.json      # 前端依赖配置
├── server/               # 后端服务
│   ├── model/            # 数据模型
│   ├── router/           # API 路由
│   ├── middleware/       # 中间件
│   └── server.js         # 服务入口
└── README.md             # 项目说明文档
```

## 快速开始

### 环境要求
- Node.js >= 18.x
- MongoDB (本地或云端)
- npm 或 yarn 包管理器

### 安装步骤

1. **克隆项目**
```bash
git clone git@github.com:xxx/restaurant-management-system-web.git
cd restaurant-management-system-web
```

2. **安装前端依赖**
```bash
cd frontend
npm install
```

3. **安装后端依赖**
```bash
cd ../server
npm install
```

4. **配置环境变量**

在 server 目录下创建 `.env` 文件：
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

### 启动项目

**开发模式**

启动后端服务：
```bash
cd server
npm start  # 或使用 nodemon server.js
```

启动前端应用：
```bash
cd frontend
npm start
```

**访问地址**
- 前端应用: http://localhost:3000
- 后端 API: http://localhost:5000

### 构建生产版本

前端构建：
```bash
cd frontend
npm run build
```

## 项目截图

系统包含以下主要页面：
- 用户首页和菜单浏览
- 餐桌预订界面
- 购物车和订单页面
- 管理员后台管理界面
- 报表生成页面

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！
