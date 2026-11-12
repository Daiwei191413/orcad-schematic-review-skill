# OrCAD 原理图评审 Skill

针对 **OrCAD Capture** 工程的证据化原理图评审。它关注连接端点、器件应用条件、电源/复位/启动网络和 ERC 处置，并把“原始事实、AI 推断、工程师结论”分开。

本仓库由 `Daiwei191413` 从零编写。它不替代芯片原厂数据手册、Capture 原生 ERC、实验室验证或设计负责人签核。

## 主要能力

- 固定 `.dsn`、库、变体、网表和数据手册版本。
- 将导出的连接 CSV 按 `refdes + pin` 比较，发现端点增加、删除或换网。
- 按风险审查电源、地、复位、时钟、启动配置、接口保护、未用引脚和测试可达性。
- 生成带位置、依据、影响、置信度与整改建议的问题记录。

## 连接差异工具

输入 CSV 必须有 `refdes,pin,net` 三列：

```powershell
python scripts/netlist_diff.py before.csv after.csv
python -m unittest discover -s tests -v
```

返回码：`0` 无连接差异，`1` 存在差异，`2` 输入错误。无差异只代表两个 CSV 的端点映射一致，不代表电路正确。

## 安装提示

> 请安装这个 Skill：`https://github.com/Daiwei191413/orcad-schematic-review-skill`。先阅读 README.md 与 SKILL.md，验证 Python 测试，然后按当前 OrCAD 工程和原厂资料执行只读评审。

## 调用示例

> 使用 `$orcad-schematic-review-skill` 评审这个 Capture 工程。先核对 DSN、库、变体、ERC、当前网表和数据手册版本；不得修改原档。把事实、推断和待工程师确认项分开输出。

