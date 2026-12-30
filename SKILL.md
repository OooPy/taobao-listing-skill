---
name: taobao-listing-preparation
description: 按完整女鞋货号读取本地唯品会商品属性、采购表和模板，预览或导出值型淘宝上架资料工作簿。
---

# 淘宝上架资料制作

使用已配置的本地表格生成一份「款式信息」。输入是一个或多个完整货号，保留前导零和连字符。运行前阅读 [README](README.md) 的数据格式说明。

1. 将各货号作为独立参数传给 `scripts/generate.py`。预览时省略 `--write`，需要保存本地文件时加上 `--write`。使用 `--config` 指定配置文件。命令示例见 [README](README.md)。
2. 核对报告中的 `missing_vip`、`blocked`、`pending` 和 `warnings`。同款冲突或类目不明时逐款说明。应填但缺依据的字段留空标黄。
3. 只在 `verified` 或 `reused` 时提供生成文件。预览时报告预计结果。工作簿只含「款式信息」纯值表。

本 Skill 的工作范围到本地导出为止。
