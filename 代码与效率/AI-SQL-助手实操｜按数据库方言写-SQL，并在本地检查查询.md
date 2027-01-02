[观看 B 站视频｜AI SQL 助手实操｜按数据库方言写 SQL，并在本地检查查询](https://www.bilibili.com/video/BV1rJmTzbEit/)

以一份只有五行的图书目录为例。先让模型把自然语言转换成 SQLite 查询，再用解释、优化、风险检查和查询计划逐步核对。

![AI SQL 助手视频封面](https://xz.sanrenjz.com/image/%E8%A7%86%E9%A2%91%E5%B0%81%E9%9D%A2_16%E6%AF%949_AI%20SQL%20%E5%8A%A9%E6%89%8B.png?imageSlim)

## 三种方式打开AI SQL 助手

1. 主程序。 打开三人聚智的「效率工具」，搜索「AI SQL 助手」，双击插件卡片。
1. 快捷搜索。 按 Alt+Space，搜索「SQL生成」。确认功能项来自「AI SQL 助手」，按回车打开。
1. 超级面板。 启用右键长按后可以长按右键。演示用 MINIPC 正式版的 Ctrl+H，选中「SQL生成」并回车。
![主程序、快捷搜索和超级面板里打开AI SQL 助手的实录](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E4%B8%89%E6%9D%A1%E6%89%93%E5%BC%80%E8%B7%AF%E7%BA%BF.png?imageSlim)

## 选择模型与数据库方言

在三人聚智的「效率工具」搜索 AI SQL 助手，双击卡片。

点右上角「供应商设置」。已有文字模型时，从「当前模型」下拉框选择。新增供应商时，按接口提供方的信息填写名称、Base URL、模型 ID 和需要的 API Key。模型列表每行支持 模型 ID | 显示名称 | text。可以点「测试」试一次请求。点「更新模型」后先核对返回目录，再点「保存供应商」使配置生效。本集用本机 Qwen 3 文本模型。格式化、风险检查和查询计划无须配置模型。

## 用自然语言生成查询

数据库选择 SQLite，在「表结构」填入 books(id INTEGER PRIMARY KEY, title TEXT, category TEXT, price REAL)。在输入框写下“查询自然类图书，价格不低于 40。只返回书名和价格，按价格从高到低。请只使用 books 表。”点「生成 SQL」。

![生成后的 SQLite 语句与说明](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E7%94%9F%E6%88%90%E6%9F%A5%E8%AF%A2.png?imageSlim)

本次实际生成的代码如下。

```sql
SELECT title, price
FROM books
WHERE category = '自然' AND price >= 40
ORDER BY price DESC;
```

右侧按内容区分 SQL 和说明。「复制 SQL」拿到第一段 SQL 代码，「复制」拿到完整回复。试跑前逐项核对列名、类别值、价格下限和排序方向。插件只生成文本。将上面语句另行交给样例库的只读连接，实际得到「海鸟观察」70、「湿地导览」48 和「乡野植物」40。

## 解释和优化同一条 SQL

点「解释 SQL」，将刚复制的查询粘贴到左侧，再点底部按钮。逐段看字段、筛选条件和排序。点「优化 SQL」后可以继续检查这条语句。实录中的模型保留了原查询，建议结合索引及查询计划判断性能。生成过程中可随时点「取消」。

## 在本地格式化与检查风险

1. 把一行排写的 SQL 粘进左侧，选择「格式化」，点「格式化 SQL」查看换行和关键子句。
1. 改用「风险检查」，检查只读查询。输出只反映插件内置规则覆盖的情况。
1. 输入测试文本 UPDATE books SET price = 40;，再点「检查风险」。插件提示缺少 WHERE，应核对影响范围。演示只检查了该文本。
## 生成为当前方言使用的计划命令

把输入换回单条只读查询，选择「查询计划」，点击「生成计划命令」。SQLite 方言会加上 EXPLAIN QUERY PLAN。本集还生成了 MySQL、PostgreSQL、SQL Server 和 Oracle 的计划命令。写入语句或同一输入框中的两条查询会触发拒绝提示。

![SQLite 查询计划命令](https://xz.sanrenjz.com/image/%E5%AE%9E%E5%BD%95%E6%88%AA%E5%9B%BE-%E6%9F%A5%E8%AF%A2%E8%AE%A1%E5%88%92.png?imageSlim)

在只读样例库中，SQLite 实际使用 idx_books_category 查找类别，另外为价格排序使用临时 B 树。SQLite 官方文档说明这两类输出代表什么。[SQLite 查询计划](https://www.sqlite.org/eqp.html)

SQL Server 的 SHOWPLAN_XML 开关各自需要独立批次，应在能处理批次分隔的客户端查看。Oracle 的计划会写入计划表。实录对这两种数据库只生成了命令。[SQL Server 官方文档](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-xml-transact-sql?view=sql-server-ver17) · [Oracle 官方文档](https://docs.oracle.com/en/database/oracle/oracle-database/26/tgsql/generating-and-displaying-execution-plans.html)

[三人聚智公开源码](https://github.com/yuhanbo758/sanrenjz/tree/main/app/software/sanrenjz-tools-ai-sql)

## 用完后结束本次运行

在三人聚智「设置 → 插件管理」展开「AI SQL 助手」，启用「退出到后台立即结束运行」。保持插件未钉住，切回原应用即可结束本次运行。

* [三人聚智介绍与下载](https://www.sanrenjz.com/sanrenjz/)
