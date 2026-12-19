[视觉设计实验室实操｜从图片提色，检查对比度并预览 SVG_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV13MU7zrE5X/?vd_source=247ac77d4ae7339ea06d0fec09aa8f70)

三人聚智下载：[三人聚智：效率工具、Python 程序与插件工作台 | 三人聚智](https://www.sanrenjz.com/sanrenjz/)

github 开源：[yuhanbo758/sanrenjz: 三人聚智：效率工具与 Python 程序管理，默认不含 Python 运行时，支持统一插件管理、快捷搜索及运行日志。](https://github.com/yuhanbo758/sanrenjz)

拿到一张参考图，可以先从中取色，再检查这些颜色用在文字上是否清楚。最后用同一个工具整理一份 SVG。本文用一张合成色块图和一份叶片矢量图演示。

![](https://xz.sanrenjz.com/image/%E8%A7%86%E9%A2%91%E5%B0%81%E9%9D%A2_16%E6%AF%949_%E8%A7%86%E8%A7%89%E8%AE%BE%E8%AE%A1%E5%AE%9E%E9%AA%8C%E5%AE%A4.png?imageSlim)

## 三种方式打开视觉设计实验室

1. 主程序。 打开三人聚智的「效率工具」，搜索「视觉设计实验室」，双击插件卡片。
1. 快捷搜索。 按 Alt+Space，搜索「色板」。确认功能项来自「视觉设计实验室」，按回车打开。
1. 超级面板。 启用右键长按后可以长按右键。演示用 MINIPC 正式版的 Ctrl+H，选中「色板提取」并回车。
![](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E4%B8%89%E6%9D%A1%E6%89%93%E5%BC%80%E8%B7%AF%E7%BA%BF.png?imageSlim)

## 打开取色器并保存色板

在三人聚智「效率工具」搜索 视觉设计实验室，双击卡片。顶部三个页面分别是「取色器」「调色台」和「SVG 美化」。

在「取色器」点「选择图片」。也可以从剪贴板粘贴图片，或把文件拖入取色区域。样例图片尺寸为 900 × 480。在「颜色数」里把 8 改成 4，得到 #F5F4EE、#152B29、#CF8D4A 和 #9BC9AF。

点击色卡复制单个 HEX，点击「复制 CSS」得到含这四个颜色的变量，点击「导出色板」保存 JSON。要对某个色块检查文字效果，可以点它旁边的「分析」。

## 在调色台对比文字和背景

把深绿 #152B29 送入调色台，配白字时显示 14.90:1。再把背景改为 #A8A8A8 并点「检查对比度」，显示 2.38:1，三项均未通过。使用「交换颜色」可以调换两者。随后用选色器将文字换成 #A82314，配白色背景可达到 7.20:1。

![](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E5%AF%B9%E6%AF%94%E5%BA%A6%E6%A3%80%E6%9F%A5.png?imageSlim)

对照比值时，WCAG 2.2 的 AA 普通文字要求至少 4.5:1，大字至少 3:1。AAA 普通文字要求至少 7:1。插件还显示 RGB 数值和背景色的互补、类似与三角色，点色块可复制 HEX。[W3C 对比度 AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · [W3C 对比度 AAA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html)

## 格式化、压缩并保存 SVG

打开「SVG 美化」，点击「打开 SVG」选择文件，或者在左侧贴入 SVG 源码。标签缺失或不闭合时，点「处理并预览」可以看到格式错误提示。

打开完整叶片 SVG 后，用「格式化」整理源码，观察右侧图形。切换「压缩」再点一次「处理并预览」，实录中的字符数从 432 降到 418，图形轮廓和颜色保持一致。「复制结果」复制处理后的代码，「保存 SVG」可另外保存一份。

![](https://xz.sanrenjz.com/image/%E6%B5%81%E7%A8%8B%E5%9B%BE-%E6%93%8D%E4%BD%9C%E5%9B%9E%E9%A1%BE.png?imageSlim)

观看完整实操

## 用完后结束本次运行

在三人聚智「设置 → 插件管理」展开「视觉设计实验室」，启用「退出到后台立即结束运行」。保持插件未钉住，切回原应用即可结束本次运行。

* [三人聚智介绍与下载](https://www.sanrenjz.com/sanrenjz/)
