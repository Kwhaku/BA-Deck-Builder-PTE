# 断箭 · PTE v3 组卡器

《断箭》PTE **v3（build 27097349）** 的独立单文件组卡器，离线可用。

## 下载 / 使用

- 直接下载：`断箭PTE组卡器_BA_ptev3.html`
- 打开方式：双击，浏览器直接打开。
- 数据源：PTE build 27097349 解包表重建，独立于正式服组卡器。
- 单位：545（正式服 547，PTE 删除 ESTSOF Officer / USMC Officer）。

## 版本

- Release tag：`ptev3`
- 工具：`v17.170-pte`
- 日期：2026-12-04

## 说明

这是组卡器，只负责单位、改件、武器与组卡；不计算 PTE 的过穿/伤害公式。

PTE 新增弹药的部分图标沿用正式服资产，可能回退为空图，不影响组卡。

## 数据来源

`断箭数据整理/02_数据/解包库_pte_27097349/`：

- `00_Units.json`
- `03_Ammunitions.json`
- `11_Weapons.json`
- `18_Modifications.json`
- `19_ModificationOptions.json`
- 其余关系表

构建链：PTE 原始表 → `build_data_from_db.py` → `apply_v173_data.py` → `align_default_stats.py` → `_deck_template.html` 注入。

## 相关

- 正式服组卡器：https://github.com/Kwhaku/BA-Deck-Builder