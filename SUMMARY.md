# 📋 项目总结 · Sky Journey for Two

## 一句话简介

**Sky Journey for Two** 是一款专为两人（情侣）设计的网页版飞行棋游戏，融合了真心话大冒险玩法，使用 React 18 + Vite 构建，支持在线一键部署到 GitHub Pages。

---

## 核心功能

| 功能模块 | 说明 |
|---|---|
| 🎲 飞行棋游戏 | 经典飞行棋规则，双人对战，支持自定义任务格比例（10%–70%） |
| 💕 任务挑战 | 五种任务库（甜蜜/温柔/好友/热恋/狂野），包含真心话与大冒险两类 |
| 📝 任务编辑器 | 内置可视化任务编辑界面，支持增删改、搜索、导入/导出 |
| 🎵 音效与 BGM | Web Audio API 生成多种音效，用户首次交互后自动播放背景音乐 |
| 🎭 动画效果 | 20+ 种 CSS 动画（浮动、弹跳、发光、心跳等） |
| 📱 响应式设计 | 适配手机与桌面端的现代化毛玻璃 UI |

---

## 技术栈

- **前端框架**: React 18（Hooks + Context）
- **构建工具**: Vite 4
- **样式**: CSS Modules + 内联样式 + CSS3 动画
- **音效**: Web Audio API
- **部署**: GitHub Actions → GitHub Pages

---

## 项目结构（精简）

```
Sky-Journey-for-Two/
├── src/
│   ├── components/     # 页面/UI 组件（主页、棋盘、弹窗、胜利页、任务编辑器）
│   ├── hooks/          # 自定义 Hook（useGame、useAudio）
│   ├── utils/          # 工具函数（gameLogic、audioManager、taskLibraryManager）
│   ├── data/           # 任务库数据（100+ 道题目）
│   ├── styles/         # 全局样式与动画
│   ├── App.jsx         # 根组件：路由各游戏阶段（home / playing / finished / taskEditor）
│   └── main.jsx        # 应用入口
├── public/             # 静态资源（图标、BGM）
├── index.html
├── vite.config.js
├── package.json
├── README.md           # 完整文档（安装、部署、玩法说明）
├── PROJECT_STATUS.md   # 重构进度报告
└── CONTRIBUTING.md     # 团队 Git 协作规范
```

---

## 快速上手

```bash
npm install      # 安装依赖
npm run dev      # 启动开发服务器（http://localhost:5173）
npm run build    # 构建生产版本
npm run preview  # 本地预览生产构建
```

---

## 当前版本 & 路线图

**当前版本**: v1.1.0（版本号维护于 README.md 更新日志）  
已完成所有核心玩法与界面功能。

待开发：
- ⏳ 在线实时对战
- ⏳ 游戏记录与统计
- ⏳ 主题皮肤切换
- ⏳ 多语言支持

---

> 详细内容请参阅 [README.md](./README.md)。
