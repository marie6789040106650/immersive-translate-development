# 沉浸式翻译插件二次开发项目

## 🌟 项目简介

基于沉浸式翻译(Immersive Translate) v1.22.2 的二次开发项目。这是一个功能强大的浏览器翻译插件,支持多种翻译服务,提供双语显示和智能页面翻译功能。

## ✨ 主要特性

- 🌐 **多翻译服务支持**: DeepL、Google、Bing、OpenAI、Claude、Gemini等
- 📖 **双语显示**: 原文与译文对照显示,提升阅读体验
- 🎯 **智能识别**: 自动识别页面主要内容进行翻译
- 📄 **多格式支持**: 支持PDF、视频字幕翻译
- 🖱 **便捷操作**: 鼠标悬停翻译、快捷键操作
- 📱 **响应式界面**: 侧边栏翻译面板,适配各种屏幕
- 🌍 **多语言界面**: 支持多种界面语言

## 📁 项目结构

```
immersive-translate-custom/     # 🔧 主要开发目录
├── manifest.json                # 插件配置文件 (Manifest V3)
├── background.js                # 后台服务工作进程
├── content_script.js            # 内容脚本 (注入到网页)
├── popup.js/popup.html          # 弹出界面
├── options.js/options.html      # 设置页面
├── side-panel.js/side-panel.html # 侧边栏
├── offscreen.js/offscreen.html  # 离屏处理
├── styles/                      # CSS样式文件
│   ├── common.css               # 通用样式
│   ├── popup.css                # 弹窗样式
│   ├── inject.css               # 注入样式
│   └── ...                      # 其他样式文件
├── _locales/                    # 多语言支持
├── icons/                       # 图标资源
├── tesseract/                   # OCR文字识别
├── wasm/                        # WebAssembly支持
├── default_config.json           # 默认配置
├── locales.json                  # 本地化配置
└── h1.22.2.0.crx               # 原始CRX文件

extracted_extension/            # 📁 原始解压文件(只读参考)
```

## 🚀 开发分支

- **master**: 原始文件备份分支
- **custom-development**: 当前开发分支 ⭐

## 🛠 开发指南

### 开发环境设置

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd immersive-translate-development
   git checkout custom-development
   ```

2. **开发工作目录**
   - 主要开发在 `immersive-translate-custom/` 目录下进行
   - 所有修改都应该在这个目录中进行

### 开发方建议

#### 🔀 **安全修改项目 (推荐)**
- ✅ 样式主题定制 (`styles/`)
- ✅ 界面布局优化 (`popup.html`, `options.html`)
- ✅ 快捷键配置 (`manifest.json` 的 `commands` 部分)
- ✅ 默认设置调整 (`default_config.json`)
- ✅ 多语言文本更新 (`_locales/`)

#### ⚠ **进阶修改项目**
- 添加新的翻译服务配置
- 扩展页面检测算法
- 优化用户交互逻辑
- 添加导出功能

#### 🚫 **高风险修改 (不推荐)**
- 核心翻译API调用逻辑
- 混淆过的核心函数
- 许可证验证相关代码

### 🧪 测试方法

1. **加载插件到浏览器**
   ```bash
   # Chrome/Edge 浏览器
   1. 打开 chrome://extensions/
   2. 开启"开发者模式"
   3. 点击"加载已解压的扩展程序"
   4. 选择 immersive-translate-custom/ 目录
   ```

2. **测试流程**
   - 确保插件正常加载
   - 测试翻译功能
   - 验证界面修改效果
   - 检查控制台错误信息

## 📋 开发工作流

1. **功能开发**
   ```bash
   # 在 custom-development 分支进行开发
   cd immersive-translate-custom/
   # 进行修改...

   # 提交更改
   git add .
   git commit -m "描述你的修改"
   ```

2. **功能分支开发**
   ```bash
   # 创建功能分支 (可选)
   git checkout -b feature/new-feature-name
   # 开发完成后合并回 custom-development
   git checkout custom-development
   git merge feature/new-feature-name
   ```

3. **版本发布**
   ```bash
   # 创建发布标签
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin --tags
   ```

## 🔧 技术栈

- **插件标准**: Chrome Extension Manifest V3
- **前端技术**: HTML5, CSS3, JavaScript (ES6+)
- **构建工具**: 原生JavaScript (无构建依赖)
- **样式框架**: Pico.css (轻量级CSS框架)
- **多语言**: Chrome i18n API
- **存储**: Chrome Storage API

## 📝 修改记录

### 当前版本: v1.22.2-custom
- ✅ 项目初始化
- ✅ 开发环境搭建
- ✅ Git工作流配置
- ✅ README文档完善

---

## ⚠ 免责声明

本项目基于沉浸式翻译插件进行二次开发,仅用于学习和研究目的。请遵守相关开源协议和法律法规。

## 📄 许可证

请参考原项目的许可证条款。

---

**当前分支**: `custom-development` ⭐
**最后更新**: 2025-10-24
**维护者**: @bypasser

## 🤝 贡献

欢迎提交Issue和Pull Request来改进这个项目!

### 贡献指南
1. Fork 这个仓库
2. 创建你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

## 📞 联系方式

如有问题或建议,请通过以下方式联系:
- 提交 GitHub Issue
- 发起 Discussion