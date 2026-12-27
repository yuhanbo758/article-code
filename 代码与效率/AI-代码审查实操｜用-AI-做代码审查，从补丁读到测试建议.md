[AI 代码审查实操｜用 AI 做代码审查，从补丁读到测试建议_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Kc27zbEbA/?vd_source=247ac77d4ae7339ea06d0fec09aa8f70)

用一个五行的 JavaScript 折扣函数演示。把代码、补丁和仓库差异交给插件，回到原文件核对报告，再实际运行一条模型提议的测试。

![AI 代码审查封面](https://xz.sanrenjz.com/image/%E8%A7%86%E9%A2%91%E5%B0%81%E9%9D%A2_16%E6%AF%949_AI%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E6%9F%A5.png?imageSlim)

## 三种方式打开AI 代码审查

1. 主程序。 打开三人聚智的「效率工具」，搜索「AI 代码审查」，双击插件卡片。
1. 快捷搜索。 按 Alt+Space，搜索「代码审查」。确认功能项来自「AI 代码审查」，按回车打开。
1. 超级面板。 启用右键长按后可以长按右键。演示用 MINIPC 正式版的 Ctrl+H，选中「代码审查」并回车。
![主程序、快捷搜索和超级面板里打开AI 代码审查的实录](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E4%B8%89%E6%9D%A1%E6%89%93%E5%BC%80%E8%B7%AF%E7%BA%BF.png?imageSlim)

## 选择文字模型

在右上方选择已有文字模型。第一次使用时打开「供应商设置」，按服务提供方的信息配置 Base URL、模型 ID 与需要的 API Key，测试后保存。实录使用本机 Qwen 3。发送前移除密钥、内部地址和敏感配置，只提交需要检查的代码。

## 审查代码并复算模型给出的测试

把下面代码贴到左侧，选「审查代码」再点「开始审查」。

```javascript
export function totalCost(items, discountPercent = 0) {
  const subtotal = items.reduce((total, item) => total + item.price * item.quantity, 0);
  if (discountPercent > 100) return 0;
  return Math.round(subtotal * (1 - discountPercent / 100));
}
```

实录报告指出折扣大于 100 时返回 0。报告中建议改为原价，最终应由业务规则决定异常输入的处理方式。还可以自己检查负数折扣和小数取整是否符合规则。

点「测试建议」再点「生成测试建议」。模型建议以单价 10、数量 2，单价 15、数量 1，折扣 10% 作为样例，同时把预期写成 55。按原函数计算，小计为 35，折后为 31.5，取整后为 32。用 Node.js 运行同一代码，实际也得到 32。可以点「复制报告」保存原文，对照后再写测试断言。

![模型生成的测试建议](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E6%B5%8B%E8%AF%95%E5%BB%BA%E8%AE%AE%E6%A0%B8%E5%AF%B9.png?imageSlim)

## 读取本地 Git Diff 和补丁

点击底部「读取 Git Diff」，选择包含 .git 的项目根目录。插件会读取相对 HEAD 的已跟踪文件差异，覆盖暂存及未暂存的变更。未跟踪文件需要另行打开。界面切到「审查 Diff」后点击运行，对照左侧差异中增加和删除的行检查输出位置。

另一种入口是「打开文件」，选择已有的 .diff 或 .patch。单个不超过 200 KB 的文本文件也可拖进代码区。插件会识别 Git Diff 内容并切换模式。

![实际读取的 Git 差异和审查报告](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-Git%E5%B7%AE%E5%BC%82%E5%AE%A1%E6%9F%A5.png?imageSlim)

## 解释、安全检查和优化建议

* 「解释代码」按输入、计算流程、输出和边界读报告。
* 「安全检查」用来检查输入约束等风险，对照报告证据和真实业务约束判断。
* 「优化建议」关注可读性和改动代价。先验证现有行为，再比较候选改法。
* 流式运行时可点「取消」。完成后用「复制报告」留档，用「清空」清掉当前输入和报告。
[三人聚智公开源码](https://github.com/yuhanbo758/sanrenjz/tree/main/app/software/sanrenjz-tools-ai-code-review)

## 用完后结束本次运行

在三人聚智「设置 → 插件管理」展开「AI 代码审查」，启用「退出到后台立即结束运行」。保持插件未钉住，切回原应用即可结束本次运行。

* [三人聚智介绍与下载](https://www.sanrenjz.com/sanrenjz/)
