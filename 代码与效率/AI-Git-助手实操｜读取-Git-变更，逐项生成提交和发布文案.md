[AI Git 助手实操｜读取 Git 变更，逐项生成提交和发布文案_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV118CozcE5q/?vd_source=247ac77d4ae7339ea06d0fec09aa8f70)

三人聚智下载：[三人聚智：效率工具、Python 程序与插件工作台 | 三人聚智](https://www.sanrenjz.com/sanrenjz/)

github 开源：[yuhanbo758/sanrenjz: 三人聚智：效率工具与 Python 程序管理，默认不含 Python 运行时，支持统一插件管理、快捷搜索及运行日志。](https://github.com/yuhanbo758/sanrenjz)

工具先读左侧的 Git 差异或历史，再按任务生成可复制的草稿。本例使用独立的图书交换日样例仓库，包含三条演示提交、一个标签、一份已暂存改动和一份未暂存改动。

![](https://xz.sanrenjz.com/image/%E8%A7%86%E9%A2%91%E5%B0%81%E9%9D%A2_16%E6%AF%949_AI%20Git%20%E5%8A%A9%E6%89%8B.png?imageSlim)

## 三种方式打开AI Git 助手

1. 主程序。 打开三人聚智的「效率工具」，搜索「AI Git 助手」，双击插件卡片。
1. 快捷搜索。 按 Alt+Space，搜索「提交助手」。确认功能项来自「AI Git 助手」，按回车打开。
1. 超级面板。 启用右键长按后可以长按右键。演示用 MINIPC 正式版的 Ctrl+H，选中「提交助手」并回车。
![](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E4%B8%89%E6%9D%A1%E6%89%93%E5%BC%80%E8%B7%AF%E7%BA%BF.png?imageSlim)

## 导入文字模型

点击「供应商设置」里的「导入 OpenCode」，同步本机已连接的供应商目录。打开「当前模型」，搜索 gpt-6-luna 并选择对应的 GPT-6 Luna。本次用 OpenCode 已有认证完成实际生成。使用其他文字服务时，也可以在供应商设置里按服务提供的信息填写地址、模型 ID 和凭据，再测试连接。

![](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-OpenCode%E4%BE%9B%E5%BA%94%E5%95%86%E8%AE%BE%E7%BD%AE.png?imageSlim)

## 选择仓库与读取范围

点击「选择仓库」并选 Git 项目根目录。看到当前分支及待处理文件数量后，在右侧选择范围。可用「读取所选范围」重新读取。各任务切换时会选推荐范围，生成前再看一次左侧内容和范围选择器。

| 读取范围 | 实录看到的内容 |
| --- | --- |
| 全部本地变更 | 暂存的 rules.mjs 增加开放时间函数，未暂存的 README.md 补充志愿者引导。 |
| 仅已暂存 | 左侧只出现登记时间函数的 Diff。 |
| 仅未暂存 | 左侧只出现志愿者引导说明。 |
| 最近 30 次提交 | 样例仓库三条提交的主题与短哈希。 |
| 最近标签以来 | v0.1.0..HEAD 的两条后续提交与变更统计。 |
| 与基准分支比较 | 基准输入 main 后回车，左侧出现 main...HEAD 文件差异和两条分支提交。 |## 依次生成五类草稿

1. 提交说明。用全部本地变更生成草稿，可以看到十点至十二点的登记时段及志愿者引导。只准备暂存区的提交说明时，先选「仅已暂存」。
1. 变更日志。按本例三条提交生成日志，核对分组与各提交短哈希。
1. Release Notes。选择最近标签以来，结果只概述可登记一至三本书和雨天活动地点两项变化。
1. PR 描述。选与 main 比较，结果包含目的、改动、测试情况、风险和回滚建议。样例输入没有测试结果，草稿写明「未提供测试结果」。核对后点「复制」。
1. 变更风险。从同一分支 Diff 查到上限从二提高到三，输出建议复核依赖方，测试零、一本、三本、四本和非整数等边界。
![](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E5%88%86%E6%94%AF%E6%AF%94%E8%BE%83%E4%B8%8EPR%E6%8F%8F%E8%BF%B0.png?imageSlim)

可以直接在左侧粘贴已有 git diff 或 git log 输出。生成期间点「取消」，状态显示「已取消」。录制前后比对仓库，暂存区、工作区和提交历史保持一致。

[三人聚智公开源码](https://github.com/yuhanbo758/sanrenjz/tree/main/app/software/sanrenjz-tools-ai-git)

## 用完后结束本次运行

在三人聚智「设置 → 插件管理」展开「AI Git 助手」，启用「退出到后台立即结束运行」。保持插件未钉住，切回原应用即可结束本次运行。

* [三人聚智介绍与下载](https://www.sanrenjz.com/sanrenjz/)
