bili 视频：[OB插件-auto3.0，AI快速生成文本和图片，支持知识库_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1hmH5zPEUD/?vd_source=247ac77d4ae7339ea06d0fec09aa8f70)

相关文档：

1. [obsidian插件：yuhanbo-auto2.0，插入、替换、定时等AI内容生成 | 余汉波 文档](https://docs.sanrenjz.com/article/obsidian%E6%8F%92%E4%BB%B6%EF%BC%9Aauto2.0%EF%BC%8C%E6%8F%92%E5%85%A5%E3%80%81%E6%9B%BF%E6%8D%A2%E3%80%81%E5%AE%9A%E6%97%B6%E7%AD%89AI%E5%86%85%E5%AE%B9%E7%94%9F%E6%88%90)
1. [Obsidian AI Auto插件：智能笔记的自动化助手，可定时生成内容 | 余汉波 文档](https://docs.sanrenjz.com/article/Obsidian%20AI%20Auto%E6%8F%92%E4%BB%B6%EF%BC%9A%E6%99%BA%E8%83%BD%E7%AC%94%E8%AE%B0%E7%9A%84%E8%87%AA%E5%8A%A8%E5%8C%96%E5%8A%A9%E6%89%8B%EF%BC%8C%E5%8F%AF%E5%AE%9A%E6%97%B6%E7%94%9F%E6%88%90%E5%86%85%E5%AE%B9)
程序小店：[程序小店 - 虚拟商品销售平台](https://shop.sanrenjz.com/product/68df17b123eb0c32a905414c)

## 🎯 项目概述

Obsidian AI 智能助手插件是一个功能强大的 Obsidian 第三方插件，集成了多种 AI 模型和智能功能，支持：

* 内容生成：基于模板和上下文的智能内容生成
* 图片生成：支持多种 AI 图片生成模型
* 知识库管理：智能向量化知识库，支持语义搜索
* 定时任务：自动化内容生成和处理
* 快速生成：自定义快捷键快速生成内容
3.1.3 版本提示：下文保留 3.0 的功能介绍。3.1.3 需要 Obsidian 桌面版 1.15.1 或更新版本。手动生成和手动索引无需插件激活码；定时生成、SMTP 邮件通知和自动索引需要激活。模型费用按所选供应商规则另计。参见 [3.1.3 官方说明](https://github.com/yuhanbo758/obsidian-yuhanbo-ai-auto/blob/3.1.3/README.md#L3)。

### 🔧 技术特性

* 多 AI 模型支持：OpenRouter、Deepseek、Gemini、Imagen 等
* 向量化搜索：基于 embedding 的语义搜索
* 实时文件监控：自动更新知识库向量
* 模块化架构：清晰的代码结构，易于扩展
## 📁 目录结构

```plain text
obsidian-yuhanbo-ai-auto2.0/
├── main.js                    # 插件核心代码（3909行）
├── manifest.json              # 插件配置清单
├── styles.css                 # UI样式定义（363行）
├── data.json                  # 用户数据存储
├── 知识库自动更新说明.md        # 知识库功能说明
├── OB插件：AI插件与Templater集成实现笔记自动化处理指南.md
├── 图片生成测试说明.md          # 图片生成功能说明
├── 插件图片生成功能升级总结.md   # 图片功能升级记录
└── Imagen模型修复总结.md        # 模型修复记录
```

## 🏗️ 核心功能模块

### 1. 主插件类 (OpenRouterPlugin)

文件位置: main.js:45-240

核心职责:

* 插件生命周期管理
* 设置加载和保存
* 命令注册和事件监听
* HTTP 服务器启动
关键方法:

* onload(): 插件初始化
* onunload(): 插件卸载清理
* loadSettings(): 加载用户设置
* saveSettings(): 保存用户设置
### 2. AI 内容生成模块

文件位置: main.js:445-585

支持的 AI 提供商:

* Gemini: Google 的生成式 AI 模型
* Deepseek: 深度求索 AI 模型
* OpenRouter: 多模型 API 聚合平台
核心方法:

* generateAIContent(prompt, model): 统一内容生成接口
* generateWithGemini(prompt, modelName): Gemini 模型调用
* generateWithDeepseek(prompt, model): Deepseek 模型调用
### 3. 图片生成模块

文件位置: main.js:500-797

支持的图片模型:

* Imagen 4.0: Google 的图片生成模型
* Gemini Image: Gemini 的图片生成功能
* Veo: 视频生成模型
核心方法:

* generateImage(prompt, model, options): 统一图片生成接口
* generateWithImagen(prompt, config, model): Imagen 模型调用
* generateWithGeminiImage(prompt, config, model): Gemini 图片生成
* saveGeneratedImages(images, baseName): 图片保存处理
### 4. 知识库管理模块

文件位置: main.js:851-1498

核心功能:

* 向量化处理: 将文档转换为向量表示
* 语义搜索: 基于向量相似度的内容检索
* 自动更新: 监控文件变化，自动更新向量
* 增量处理: 只处理变更的文件，节省 API 调用
关键方法:

* createKnowledgeBase(config): 创建知识库
* updateKnowledgeBase(id, forceUpdate): 更新知识库
* searchKnowledgeBase(query, id, topK): 语义搜索
* processFileForKnowledgeBase(file, kb): 文件向量化处理
### 5. 定时任务模块

文件位置: main.js:254-443

功能特性:

* 多种调度类型: 一次性、每日定时
* 模板支持: 基于模板生成内容
* 文件路径解析: 支持 Dataview 查询和文件链接
* 自动文件命名: 支持时间戳和自定义命名
核心方法:

* startAllScheduledTasks(): 启动所有定时任务
* startScheduledTask(task): 启动单个任务
* stopAllScheduledTasks(): 停止所有任务
### 6. UI 界面模块

文件位置: main.js:1822-3909

主要界面组件:

* PromptModal: 内容生成对话框
* ImageGenerationModal: 图片生成对话框
* KnowledgeBaseModal: 知识库配置对话框
* ScheduledTaskModal: 定时任务配置对话框
* OpenRouterSettingTab: 插件设置页面
![](https://gdsx.sanrenjz.com/image/Obsidian%E6%8F%92%E4%BB%B6-auto3.0%EF%BC%9AAI%E5%BF%AB%E9%80%9F%E7%94%9F%E6%88%90%E6%96%87%E6%9C%AC%E5%92%8C%E5%9B%BE%E7%89%87%EF%BC%9A%E6%94%AF%E6%8C%81%E7%9F%A5%E8%AF%86%E5%BA%93%E6%A3%80%E7%B4%A2%E5%92%8C%E5%AE%9A%E6%97%B6%E4%BB%BB%E5%8A%A1_16_9_2560x1440.png?imageSlim)

## 🔧 运行环境

### 必需环境

* Obsidian: 版本 0.15.0 或更高
* 操作系统: Windows/macOS/Linux
* 网络连接: 用于 API 调用
### 可选环境

* Ollama: 本地 AI 模型服务（默认端口 11434）
* Templater 插件: 增强模板功能
## 📦 安装步骤

### 方法 1: 手动安装

1. 下载插件文件
```bash
# 下载必需的3个文件
- main.js
- manifest.json  
- styles.css
```

1. 创建插件目录
```bash
# 在Obsidian库中创建插件目录
.obsidian/plugins/obsidian-yuhanbo-ai-auto2.0/
```

1. 复制文件
```bash
# 将下载的文件复制到插件目录
cp main.js manifest.json styles.css .obsidian/plugins/obsidian-yuhanbo-ai-auto2.0/
```

1. 启用插件
* 重启 Obsidian
* 进入 设置 → 第三方插件
* 找到 "yuhanbo-ai-auto" 并启用
### 方法 2: 开发者安装

1. 克隆仓库
```bash
git clone [repository-url]
cd obsidian-yuhanbo-ai-auto2.0
```

1. 链接到 Obsidian
```bash
# 创建符号链接到Obsidian插件目录
ln -s $(pwd) /path/to/your/vault/.obsidian/plugins/obsidian-yuhanbo-ai-auto2.0
```

## ⚙️ 配置说明

### 1. API 密钥配置

在插件设置中配置以下 API 密钥：

```javascript
// 必需的API密钥
{
  "openrouterApiKey": "your-openrouter-api-key",
  "geminiApiKey": "your-gemini-api-key", 
  "deepseekApiKey": "your-deepseek-api-key"
}
```

### 2. 知识库配置

```javascript
// 知识库配置示例
{
  "knowledgeBases": [{
    "id": "kb-001",
    "name": "我的知识库",
    "path": "知识库",
    "embeddingProvider": "gemini",
    "embeddingModel": "text-embedding-004",
    "vectorPath": "知识库/.vectors",
    "autoUpdate": true,
    "updateFrequency": 10
  }]
}
```

### 3. 图片生成配置

```javascript
// 图片生成设置
{
  "imageGenerationPath": "images",
  "defaultImageModel": "imagen-4.0-generate-001",
  "imageSize": "1K",
  "aspectRatio": "1:1", 
  "numberOfImages": 1
}
```

## 🚀 使用方法

### 1. 内容生成

### 快速生成

1. 选中文本
1. 使用快捷键 Ctrl+Shift+G
1. 选择 AI 模型
1. 输入提示词
1. 点击生成
### 模板生成

1. 创建模板文件
1. 在设置中配置模板路径
1. 使用命令面板调用 "AI 生成内容"
1. 选择模板和模型
### 2. 图片生成

1. 使用命令 "生成图片"
1. 输入图片描述
1. 选择图片模型和参数
1. 点击生成
1. 图片自动保存到指定目录
### 3. 知识库管理

### 创建知识库

1. 进入插件设置
1. 点击 "添加知识库"
1. 配置知识库参数
1. 点击创建
### 使用语义搜索

1. 在内容生成时选择知识库
1. 系统自动检索相关内容
1. 基于检索结果生成内容
### 4. 定时任务

### 创建定时任务

1. 进入插件设置
1. 点击 "添加定时任务"
1. 配置源文件、目标路径、模型
1. 设置执行时间
1. 保存任务
### 任务类型

* 一次性任务: 指定时间执行一次
* 每日任务: 每天定时执行
## 🔌 API 接口说明

### 1. 外部 API 调用

### Gemini API

```javascript
// 内容生成
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={apiKey}

// 向量生成  
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:embedContent?key={apiKey}

// 图片生成
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:predict?key={apiKey}
```

### OpenRouter API

```javascript
// 内容生成
POST https://openrouter.ai/api/v1/chat/completions

// 向量生成
POST https://openrouter.ai/api/v1/embeddings
```

### Deepseek API

```javascript
// 内容生成
POST https://api.deepseek.com/v1/chat/completions
```

### Ollama API (本地)

```javascript
// 向量生成
POST http://localhost:11434/api/embeddings
```

### 2. 内部 HTTP 服务

插件启动本地 HTTP 服务器（端口 27123）用于模板管理：

```javascript
// 获取模板列表
POST http://localhost:27123
{
  "action": "getTemplates",
  "path": "templates",
  "searchText": ""
}

// 获取模板内容
POST http://localhost:27123  
{
  "action": "getTemplateContent",
  "path": "templates/example.md"
}
```

## 🎨 样式系统

### CSS 变量使用

插件使用 Obsidian 的 CSS 变量系统，确保与主题兼容：

```css
/* 主要颜色变量 */
--background-primary: 主背景色
--background-modifier-border: 边框色
--text-normal: 普通文本色
--text-muted: 次要文本色
--interactive-accent: 强调色
--interactive-hover: 悬停色
```

### 主要样式类

* .prompt-modal: 对话框样式
* .setting-item-description: 设置项描述
* .kb-list-item: 知识库列表项
* .task-item: 任务列表项
## ❓ 常见问题解答

### Q: 如何获取 API 密钥？

A: API 密钥获取方法

* Gemini: 访问 [Google AI Studio](https://aistudio.google.com/)
* OpenRouter: 访问 [OpenRouter](https://openrouter.ai/)
* Deepseek: 访问 [Deepseek](https://platform.deepseek.com/)
### Q: 知识库向量化失败怎么办？

A: 检查以下项目

1. 确认 API 密钥正确
1. 检查网络连接
1. 确认文件路径存在
1. 查看控制台错误信息
### Q: 图片生成失败怎么办？

A: 常见解决方案

1. 检查 Gemini API 密钥
1. 确认图片保存路径存在
1. 检查提示词是否符合内容政策
1. 尝试更换图片模型
### Q: 定时任务不执行怎么办？

A: 排查步骤

1. 检查任务配置是否正确
1. 确认源文件路径存在
1. 检查目标路径权限
1. 查看任务状态指示器
### Q: 如何自定义模型？

A: 添加自定义模型

1. 进入插件设置
1. 点击 "添加自定义模型"
1. 输入模型标识和显示名称
1. 选择对应的提供商
1. 保存配置
### Q: 如何备份插件数据？

A: 备份方法

1. 复制 data.json 文件
1. 备份知识库向量文件夹
1. 导出插件设置
1. 保存自定义模板
### Q: 插件更新后设置丢失怎么办？

A: 恢复设置

1. 检查 data.json 文件是否存在
1. 重新导入备份的设置
1. 重新配置 API 密钥
1. 重建知识库索引
### Q: 如何优化 API 调用成本？

A: 成本优化建议

1. 使用增量更新而非强制更新
1. 合理设置知识库更新频率
1. 选择成本较低的模型
1. 避免重复处理相同内容
## 📝 开发说明

### 代码结构

* 模块化设计: 功能模块相对独立
* 事件驱动: 基于 Obsidian 事件系统
* 异步处理: 大量使用 async/await
* 错误处理: 完善的错误捕获和提示
### 扩展指南

1. 添加新的 AI 提供商: 在生成方法中添加新的 case
1. 自定义 UI 组件: 继承 Obsidian 的 Modal 类
1. 新增配置项: 在 DEFAULT_SETTINGS 中添加
1. 添加新命令: 在 onload 中注册新命令
## 👨‍💻 作者信息

余汉波 - 编程爱好者-量化交易和效率工具开发

* GitHub: [@yuhanbo758](https://github.com/yuhanbo758)
* Email: yuhanbo@sanrenjz.com
* Website: [三人聚智](https://www.sanrenjz.com/)
## 🌐 相关链接

* 🏠 [项目主页](https://www.sanrenjz.com/)
* 📚 [在线文档](https://docs.sanrenjz.com/)（财经、代码和库文档等）
* 🛒 [插件商店](https://shop.sanrenjz.com/)（个人开发的所有程序，包括开源和不开源）
## 联系我们

[联系我们 - 三人聚智-余汉波](https://www.sanrenjz.com/contact_us/)

python 程序管理工具下载：[sanrenjz - 三人聚智-余汉波](https://www.sanrenjz.com/sanrenjz/)

效率工具程序管理下载：[sanrenjz-tools - 三人聚智-余汉波](https://www.sanrenjz.com/sanrenjz-tools/)

![](https://gdsx.sanrenjz.com/image/sanrenjz_yuhanbolh_yuhanbo758.png?imageSlim&t=1ab9b82c-e220-8022-beff-e265a194292a)

![](https://gdsx.sanrenjz.com/PicGo/%E6%89%93%E8%B5%8F%E7%A0%81500.png)

## 🙏 致谢

感谢所有为本项目贡献代码和想法的开发者们！

---

⭐ 如果这个项目对您有帮助，请给它一个 Star！

