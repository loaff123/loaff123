# Siyan Zhao

> [!IMPORTANT]
> **Here from one of my PRs?**
>
> I’m using **Astra 6.3** to contribute bug fixes to open-source projects. I’ve personally reviewed some of these PRs. If you’d rather not review AI-assisted PRs, feel free to ignore mine. No reply needed.
>
> 我最近在用 **Astra 6.3** 帮开源项目修 bug，想为社区出点力。其中一部分 PR 我亲自审核过。如果你不习惯这种 AI 辅助的 PR，直接忽略我的就好，不用特意回复。

I studied for a **Bachelor of Commerce** and a **Master of Information Technology** at the University of Melbourne.

I like finding small examples that show exactly where software gives the wrong answer.

As of 26 December 2026, [**145 of my pull requests**](https://github.com/search?q=is%3Apublic+is%3Apr+author%3Aloaff123+is%3Amerged+-user%3Aloaff123&type=pullrequests) have been merged across **80 public repositories** owned by others.

## Three edges, zero weight

In [NetworKit #1533](https://github.com/networkit/networkit/pull/1533), importing a sparse matrix kept all three edges but turned their weights into zeros. The importer was treating weights like integer row indices. I changed it to keep the fractional values and tested both import paths.

[![The same three edges before and after the fix. Their weights changed from all zeros to 0.25, 0.50 and 0.75, totalling 1.50.](assets/weights.svg)](https://github.com/networkit/networkit/pull/1533/files)

## Other merged fixes

| Pull request | What changed |
| --- | --- |
| [pyecharts #2494](https://github.com/pyecharts/pyecharts/pull/2494) | A missing group in a box plot used to add two empty rows, shifting the next box to the wrong label. It now leaves just one empty row. |
| [PyTables #1355](https://github.com/PyTables/PyTables/pull/1355) | Appending structured NumPy arrays now preserves field values across byte orders and copies the right rows from strided views. |
| [python-quantities #275](https://github.com/python-quantities/python-quantities/pull/275) | Corrected a **1,000×** conversion error. One pond is a gram-force, or 0.00980665 N. |
| [netCDF4-Python #1503](https://github.com/Unidata/netcdf4-python/pull/1503) | Kept numeric attributes intact when writing arrays with a different byte order from the host. [Released in 1.7.5](https://github.com/Unidata/netcdf4-python/blob/v1.7.5rel/Changelog#L7) |
| [h5netcdf #327](https://github.com/h5netcdf/h5netcdf/pull/327) | Fixed a `TypeError` when reading HDF5 attributes that point to an object or a region. [Released in 1.8.3](https://github.com/h5netcdf/h5netcdf/releases/tag/v1.8.3) |
| [cftime #420](https://github.com/Unidata/cftime/pull/420) | Fixed year-zero dates in idealised calendars when callers pass `has_year_zero=False`. [Released in 1.6.6.1](https://github.com/Unidata/cftime/blob/v1.6.6.1rel/Changelog#L3-L4) |

## Projects you can try

- **[QueryWitness](https://github.com/loaff123/querywitness)** finds small SQLite databases where two queries disagree. [One row containing NULL](https://github.com/loaff123/querywitness/blob/main/benchmarks/v1/witnesses/count_nullable/fixture.sql) is enough for `COUNT(x)` to return 0 and `COUNT(*)` to return 1.
- **[BijectionLens](https://github.com/loaff123/bijectionlens)** checks whether two unordered lists of numbers can be paired one-to-one within a tolerance, even with repeated values. [Validation on 66,067 small graphs](https://github.com/loaff123/bijectionlens/blob/main/docs/validation.md)
- **[CALIBRE 01](https://github.com/loaff123/calibre-01)** is an interactive mechanical chronograph built with Three.js. [Open the watch](https://loaff123.github.io/calibre-01/) and press **E** to separate its seven assemblies.

The linked patches, test cases and examples show how to check the results.

<details>
<summary><strong>简体中文</strong></summary>

我在墨尔本大学攻读**商学学士**和**信息技术硕士**学位。

我喜欢用尽可能小的例子，找出程序在什么情况下会悄悄算错。

截至 2026 年 12 月 26 日，我有 [**145 个 PR**](https://github.com/search?q=is%3Apublic+is%3Apr+author%3Aloaff123+is%3Amerged+-user%3Aloaff123&type=pullrequests) 已被合并，涉及 **80 个公开仓库**，不含我自己名下的仓库。

### 开源贡献

在 [NetworKit #1533](https://github.com/networkit/networkit/pull/1533) 的例子里，导入稀疏矩阵后，三条边都在，权重却从 0.25、0.50、0.75 全变成了零。原因是程序把权重也转成了行索引用的整数类型。我修正了类型转换，并为两条导入路径补上了测试。

- [pyecharts #2494](https://github.com/pyecharts/pyecharts/pull/2494) 修复了箱线图中缺失分组多占一行、导致后面的箱体与横轴标签错位的问题。
- [PyTables #1355](https://github.com/PyTables/PyTables/pull/1355) 修复了追加结构化数组时因字节序不同而改变字段值、切片取错行的问题。
- [python-quantities #275](https://github.com/python-quantities/python-quantities/pull/275) 修正了相差 1,000 倍的力单位换算。1 pond 是 1 克力，等于 0.00980665 牛顿。
- [netCDF4-Python #1503](https://github.com/Unidata/netcdf4-python/pull/1503) 修复了写入字节序与主机不同的数组时，数值属性失真的问题。
- [h5netcdf #327](https://github.com/h5netcdf/h5netcdf/pull/327) 修复了读取 HDF5 对象引用和区域引用属性时的类型错误。
- [cftime #420](https://github.com/Unidata/cftime/pull/420) 修复了理想化历法在传入 `has_year_zero=False` 时无法正确创建零年日期的问题。

### 个人项目

- [QueryWitness](https://github.com/loaff123/querywitness) 寻找能让两条 SQL 查询返回不同结果的小型 SQLite 数据库，并保存可复现的反例。
- [BijectionLens](https://github.com/loaff123/bijectionlens) 检查两组无序数值能否在给定容差内一一配对，并解释配对失败的原因。
- [CALIBRE 01](https://loaff123.github.io/calibre-01/) 是一只用 Three.js 制作的交互式机械计时表。按 **E** 可以拆开七个组件，观察内部结构。

上面的代码改动、测试和示例都可以公开核对。

</details>
