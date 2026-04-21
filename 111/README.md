# vue-learn 项目说明

## 技术栈
- Vue 3.5.30
- Vue Router 5.0.3
- Vite 7.3.1 (构建工具)

## 项目结构
```
src/
├── main.js          # 入口文件，挂载到 #app
├── App.vue         # 根组件
├── router/index.js # 路由配置
├── views/         # 页面视图
│   ├── HomeView.vue
│   └── AboutView.vue
├── components/    # 组件
└── assets/        # 静态资源 (css, 图片)
```

## 可用命令
| 命令 | 说明 |
|------|------|
| npm run dev | 启动开发服务器 (热更新) |
| npm run build | 构建生产版本 |
| npm run preview | 预览生产构建 |

## 特性
- `@` 别名指向 `src/`
- Vue DevTools 插件已启用
- 无测试、无 lint (学习项目)