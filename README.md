# 沉浸式翻译插件二次开发项目

## 📁 项目结构

```
immersive-translate-custom/     # 主要开发目录
├── manifest.json                # 插件配置文件
├── background.js                # 后台服务工作进程
├── content_script.js            # 内容脚本
├── popup.js/popup.html          # 弹出界面
├── options.js/options.html      # 设置页面
├── side-panel.js/side-panel.html # 侧边栏
├── styles/                      # CSS样式文件
├── _locales/                    # 多语言支持
├── icons/                       # 图标资源
└── ...                          # 其他资源文件

extracted_extension/            # 原始解压文件(只读参考)
```

## 🚀 开发分支

- **master**: 原始文件备份分支
- **custom-development**: 当前开发分支 ⭐

## 🛠 开发说明

当前工作目录: `immersive-translate-custom/`

你可以在这个分支上进行任何修改,包括:
- 修改界面样式
- 添加新功能
- 集成新的翻译服务
- 优化用户体验

## 📋 开发流程

1. 在 `immersive-translate-custom/` 目录下进行修改
2. 测试完成后提交到 `custom-development` 分支
3. 如需要可以创建其他功能分支
4. 最终可以合并回主分支或创建发布版本

## 🔧 加载插件进行测试

1. 打开 Chrome/Edge 浏览器
2. 进入 `chrome://extensions/`
3. 开启"开发者模式"
4. 点击"加载已解压的扩展程序"
5. 选择 `immersive-translate-custom/` 目录

---

**当前分支**: `custom-development`
**最后更新**: 2025-10-24