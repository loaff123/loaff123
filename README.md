# Siyan Zhao

> [!IMPORTANT]
> **Here from one of my PRs?**
>
> I’m using **Astra 6.3** to contribute bug fixes to open-source projects. I’ve personally reviewed some of these PRs. If you’d rather not review AI-assisted PRs, feel free to ignore mine. No reply needed.
>
> 我最近在用 **Astra 6.3** 帮开源项目修 bug，想为社区出点力。其中一部分 PR 我亲自审核过。如果你不习惯这种 AI 辅助的 PR，直接忽略我的就好，不用特意回复。

I like finding small examples that show exactly where software gives the wrong answer. I studied for a **Bachelor of Commerce** and a **Master of Information Technology** at the University of Melbourne.

As of 31 December 2026, [**299 of my pull requests**](https://github.com/search?q=author%3Aloaff123+is%3Apr+is%3Amerged+is%3Apublic+-user%3Aloaff123&type=pullrequests) have been merged across **160 public repositories** owned by others.

[Portfolio](https://loaff123.github.io/) · [All projects](https://loaff123.github.io/?category=all#work) · [Interactive fixes](https://loaff123.github.io/#open-source)

## Three edges, zero weight

In [NetworKit #1533](https://github.com/networkit/networkit/pull/1533), importing a sparse matrix kept all three edges but turned their weights into zeros. The importer was treating weights like integer row indices. I changed it to keep the fractional values and tested both import paths.

[![The same three edges before and after the fix. Their weights changed from all zeros to 0.25, 0.50 and 0.75, totalling 1.50.](assets/weights.svg)](https://github.com/networkit/networkit/pull/1533/files)

## Recent merged fixes

| Pull request | What changed |
| --- | --- |
| [Chart.js #12774](https://github.com/chartjs/Chart.js/pull/12774) | Clicking WEEK 4 in a sales legend hid the budget bar. I moved the multiline label back inside its click area. [Compare the two layouts](https://loaff123.github.io/#open-source) |
| [go-sqlite3 #1515](https://github.com/mattn/go-sqlite3/pull/1515) | SQLite treated `-1` as true, but the Go driver read the same flag as false. I changed the check from positive to nonzero and tested `-1`, `0` and `2`. |
| [FinanceToolkit #1139](https://github.com/JerBouma/FinanceToolkit/pull/1139) | A 30-year loan of 360,000 produced an infinite monthly payment at an annual rate of `1e-16`. I used `log1p` and `expm1` to preserve the tiny rate. The payment rounds to 1,000.00. |
| [React Hook Form #14240](https://github.com/react-hook-form/react-hook-form/pull/14240) | Pressing Enter in the developer tools filter submitted the surrounding form. I separated the filter from the form without intercepting keyboard events. |

<details>
<summary>More fixes in scientific Python and data visualisation</summary>

| Pull request | What changed |
| --- | --- |
| [pyecharts #2494](https://github.com/pyecharts/pyecharts/pull/2494) | A missing group in a box plot used to add two empty rows, shifting the next box to the wrong label. It now leaves just one empty row. |
| [PyTables #1355](https://github.com/PyTables/PyTables/pull/1355) | Appending structured NumPy arrays now preserves field values across byte orders and copies the right rows from strided views. |
| [python-quantities #275](https://github.com/python-quantities/python-quantities/pull/275) | Corrected a **1,000×** conversion error. One pond is a gram-force, or 0.00980665 N. |
| [netCDF4-Python #1503](https://github.com/Unidata/netcdf4-python/pull/1503) | Kept numeric attributes intact when writing arrays with a different byte order from the host. [Released in 1.7.5](https://github.com/Unidata/netcdf4-python/blob/v1.7.5rel/Changelog#L7) |
| [h5netcdf #327](https://github.com/h5netcdf/h5netcdf/pull/327) | Fixed a `TypeError` when reading HDF5 attributes that point to an object or a region. [Released in 1.8.3](https://github.com/h5netcdf/h5netcdf/releases/tag/v1.8.3) |
| [cftime #420](https://github.com/Unidata/cftime/pull/420) | Fixed year-zero dates in idealised calendars when callers pass `has_year_zero=False`. [Released in 1.6.6.1](https://github.com/Unidata/cftime/blob/v1.6.6.1rel/Changelog#L3-L4) |

</details>

## Projects you can try

- **[Glass Machine](https://loaff123.github.io/#project-glass-machine)** Click a pixel in a lunar landing. Trace it back through a CPU instruction to the logic gates. [Source](https://github.com/loaff123/glass-machine)
- **[Faultline](https://loaff123.github.io/#project-faultline)** Replay a write that vanished after the leader acknowledged it. Change when the leader replies and compare the traces. [Source](https://github.com/loaff123/faultline)
- **[Mechanica](https://loaff123.github.io/#project-mechanica)** Drag the crank until the pen arm hits a pin. Try a different linkage and see if it can turn all the way. [Source](https://github.com/loaff123/mechanica)

<details>
<summary>SQL, numerical matching and a mechanical watch</summary>

- **[QueryWitness](https://github.com/loaff123/querywitness)** finds small SQLite databases where two queries disagree. [One row containing NULL](https://github.com/loaff123/querywitness/blob/main/benchmarks/v1/witnesses/count_nullable/fixture.sql) is enough for `COUNT(x)` to return 0 and `COUNT(*)` to return 1.
- **[BijectionLens](https://github.com/loaff123/bijectionlens)** checks whether two unordered lists of numbers can be paired one-to-one within a tolerance, even with repeated values. [Validation on 66,067 small graphs](https://github.com/loaff123/bijectionlens/blob/main/docs/validation.md)
- **[CALIBRE 01](https://github.com/loaff123/calibre-01)** is an interactive mechanical chronograph built with Three.js. [Open the watch](https://loaff123.github.io/calibre-01/) and press **E** to separate its seven assemblies.

</details>

<details>
<summary><strong>简体中文</strong></summary>

我喜欢用尽可能小的例子，找出程序在什么情况下会悄悄算错。我在墨尔本大学攻读**商学学士**和**信息技术硕士**学位。

截至 2026 年 12 月 31 日，我有 [**299 个 PR**](https://github.com/search?q=author%3Aloaff123+is%3Apr+is%3Amerged+is%3Apublic+-user%3Aloaff123&type=pullrequests) 已被合并，涉及 **160 个公开仓库**，不含我自己名下的仓库。

[个人主页](https://loaff123.github.io/zh.html) · [全部作品](https://loaff123.github.io/zh.html?category=all#work) · [交互式修复案例](https://loaff123.github.io/zh.html#open-source)

### 开源贡献

在 [NetworKit #1533](https://github.com/networkit/networkit/pull/1533) 的例子里，导入稀疏矩阵后，三条边都在，权重却从 0.25、0.50、0.75 全变成了零。原因是程序把权重也转成了行索引用的整数类型。我修正了类型转换，并为两条导入路径补上了测试。

- [Chart.js #12774](https://github.com/chartjs/Chart.js/pull/12774) 点击销售额图例最后一行却隐藏了预算柱。我调整了多行标签的位置，让文字回到正确的点击区域。[对照修复前后](https://loaff123.github.io/zh.html#open-source)
- [go-sqlite3 #1515](https://github.com/mattn/go-sqlite3/pull/1515) 同一个布尔字段存着 `-1`，SQLite 判为真，Go 驱动却读成假。我把判断条件从大于零改成非零，用 `-1`、`0` 和 `2` 做了回归测试。
- [FinanceToolkit #1139](https://github.com/JerBouma/FinanceToolkit/pull/1139) 一笔 36 万、期限 30 年的贷款，年利率为 `1e-16` 时月供竟然是无穷大。我用 `log1p` 和 `expm1` 保留微小利率的精度，算出的月供四舍五入后为 1,000.00。
- [React Hook Form #14240](https://github.com/react-hook-form/react-hook-form/pull/14240) 在开发工具里筛选字段时，按回车会意外提交外层表单。我把筛选框与表单分开，保留了浏览器原有的键盘行为。

<details>
<summary>更多科学计算和数据可视化修复</summary>

- [pyecharts #2494](https://github.com/pyecharts/pyecharts/pull/2494) 修复了箱线图中缺失分组多占一行、导致后面的箱体与横轴标签错位的问题。
- [PyTables #1355](https://github.com/PyTables/PyTables/pull/1355) 修复了追加结构化数组时因字节序不同而改变字段值、切片取错行的问题。
- [python-quantities #275](https://github.com/python-quantities/python-quantities/pull/275) 修正了相差 1,000 倍的力单位换算。1 pond 是 1 克力，等于 0.00980665 牛顿。
- [netCDF4-Python #1503](https://github.com/Unidata/netcdf4-python/pull/1503) 修复了写入字节序与主机不同的数组时，数值属性失真的问题。
- [h5netcdf #327](https://github.com/h5netcdf/h5netcdf/pull/327) 修复了读取 HDF5 对象引用和区域引用属性时的类型错误。
- [cftime #420](https://github.com/Unidata/cftime/pull/420) 修复了理想化历法在传入 `has_year_zero=False` 时无法正确创建零年日期的问题。

</details>

### 个人项目

- **[Glass Machine](https://loaff123.github.io/zh.html#project-glass-machine)** 点选月球着陆画面里的一个像素，沿处理器指令追到逻辑门。 [源码](https://github.com/loaff123/glass-machine)
- **[Faultline](https://loaff123.github.io/zh.html#project-faultline)** 回放一次主节点已经确认、数据却丢失的写入。改变回复时机，对比两次日志。 [源码](https://github.com/loaff123/faultline)
- **[Mechanica](https://loaff123.github.io/zh.html#project-mechanica)** 转动曲柄，找出画笔支架撞上销钉的位置，再换一组连杆试试能否转完一圈。 [源码](https://github.com/loaff123/mechanica)

<details>
<summary>SQL、数值匹配和机械表</summary>

- [QueryWitness](https://github.com/loaff123/querywitness) 寻找能让两条 SQL 查询返回不同结果的小型 SQLite 数据库，并保存可复现的反例。
- [BijectionLens](https://github.com/loaff123/bijectionlens) 检查两组无序数值能否在给定容差内一一配对，并解释配对失败的原因。
- [CALIBRE 01](https://loaff123.github.io/calibre-01/) 是一只用 Three.js 制作的交互式机械计时表。按 **E** 可以拆开七个组件，观察内部结构。

</details>

</details>
