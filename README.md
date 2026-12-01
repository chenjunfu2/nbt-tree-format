# nbt-tree-format

把 NBT 结构输出为树形 Markdown 大纲：每行「类型符号 + **加粗名称** + 英文冒号 + 说明」，用 `├─`/`└─`/`│` 表达层级，另有 `↳` 分支行表达值类型多态。支持 JSON、JSON-encoded NBT 与 SNBT。

```md
`{}` **tag**: 父标签。
 └─ `{}` **Fireworks**: 烟花火箭的参数。
     ├─ `B` **Flight**: （可选，默认 0）飞行时间，单位为火药数。
     └─ `[]` **Explosions**: （可选）每次爆裂的数据。
         └─ `{}`: 一个烟火样式。
             └─ `B` **Type**: （可选）爆裂形态：0 小型球状、1 大型球状、2 星形、3 苦力怕状、4 喷发状。
```

（节选，完整规则与全部示例见 [SKILL.md](SKILL.md)。）

## 安装

复制到 agent 的 skills 目录，或直接 `git clone` 到该目录：

```powershell
Copy-Item -Recurse -Force .\nbt-tree-format "$env:USERPROFILE\.agents\skills\nbt-tree-format"
```

## 校验

```bash
python check_tree_format.py 报告.md -o check-report.txt
```

参数见 `python check_tree_format.py --help`，规则见 [SKILL.md](SKILL.md)。

## 许可

MIT，详见 [LICENSE](LICENSE)。
