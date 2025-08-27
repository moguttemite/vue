# Vue 3 学习项目

这是一个手动创建的Vue 3学习项目，用于学习Vue的基础概念。

## 项目结构

```
vue/
├── index.html          # HTML入口文件
├── package.json        # 项目配置和依赖
├── vite.config.js      # Vite构建工具配置
├── src/
│   ├── main.js         # Vue应用入口
│   └── App.vue         # 根组件
└── public/             # 静态资源目录
```

## 学习内容

这个项目包含了Vue 3的基础概念：

1. **模板语法 (Template Syntax)**
   - 文本插值 `{{ }}`
   - 指令 `v-model`, `v-for`, `@click`

2. **响应式数据 (Reactive Data)**
   - `data()` 函数
   - 数据绑定

3. **方法 (Methods)**
   - 事件处理
   - 数据操作

4. **组件结构 (Component Structure)**
   - `<template>` - 模板
   - `<script>` - 逻辑
   - `<style>` - 样式

## 运行项目

1. 安装依赖：
```bash
npm install
```

2. 启动开发服务器：
```bash
npm run dev
```

3. 构建生产版本：
```bash
npm run build
```

## 功能示例

- **计数器**: 演示数据绑定和事件处理
- **输入框**: 演示双向数据绑定 (v-model)
- **待办列表**: 演示列表渲染和数组操作

## 下一步学习

- Vue Router (路由)
- Vuex/Pinia (状态管理)
- 组件通信
- 生命周期钩子
- 组合式API (Composition API)
