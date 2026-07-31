# 🧠 数学一 / 408 独立智能组卷 V2（smart-paper-generator）

Obsidian DataviewJS 视图：数学一与 408 **分开扫描、独立组卷**，按科目权重配额抽题，优先抽取低等级、降级、已到复习日的题目。

## 功能

- **独立组卷**：数学一（高数/线代/概率 = 3:1:1）与 408（数据结构/计组/操作系统/计网 = 45:45:35:25）互不混卷
- **唯一科目标签分类**：一篇题目笔记计为一道题；多张『题目』图片视为同一道题的连续页面
- **相同题图去重**：同一张题图只入库一次
- **配额分配**：最大余数法按权重分题；科目库存不足时按剩余科目权重自动补位并在摘要提示
- **个性化抽题**：确定性哈希 + 指数分布加权随机，低等级 / 降级 / 到期 / 未复习题抽取概率更高
- **结果表格**：题号 / 科目 / 来源 / 题图 / 选题依据（等级、降级、到期、未复习状态一目了然）
- **打印/PDF**：本卷按每页 1 题排版另存 PDF（Windows 下延迟释放图片资源）

## 使用

把 `smart-paper-generator` 文件夹放进 Obsidian 库（例如 `_Scripts/smart-paper-generator`），在任意笔记中插入 DataviewJS 代码块：

````markdown
```dataviewjs
dv.view("_Scripts/smart-paper-generator")
```
````

## 数据口径

| 维度 | 说明 |
| --- | --- |
| 科目标签 | `#AM / #LA / #P&S`（数学一）；`#DS / #CO / #OS / #CN`（408），兼容中文别名与层级标签 |
| 题目页 | 带『题目』标记嵌入图片的笔记；一题多图 = 连续页 |
| 优先级 | 低等级、`regressed`、`next_review <= 今天`、从未复习 → 更高抽取权重 |

## 配置

编辑 `view.js` 顶部的 `CONFIG`：

- `defaultPaperType` / `questionCountOptions` / `maxQuestionCount`：默认试卷类型与题数选项
- `paperTypes`：各试卷的科目、权重、满分配置（`tagRoots` 可加别名标签）
- `printImageLoadTimeoutMs` / `printResourceReleaseDelayMs`：打印图片加载超时与资源释放延迟

## 依赖

- Obsidian + **Dataview** 插件（必需）

## 许可证

MIT License