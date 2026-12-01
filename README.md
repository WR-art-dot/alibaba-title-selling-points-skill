# 阿里巴巴国际站标题与商品卖点 Skill

给 AI 用的技能包：输入产品资料，输出可直接上架的英文标题矩阵和五段式英文卖点。面向 Alibaba.com 跨境卖家、外贸业务员和店铺运营。

网页版（无需安装，浏览器直接读）：**https://WR-art-dot.github.io/alibaba-title-selling-points-skill/**

## 输出规格

| 项目 | 规格 |
| --- | --- |
| 标题数量 | 8–15 条，按五类搜索意图轮换 |
| 标题字符 | 110–120 字符（含空格），Title Case，正文无标点 |
| 标题附加 | 末尾标注实测字符数，形如 `— 118 chars` |
| 卖点结构 | 恰好五段，段落标题固定且顺序不变 |
| 卖点字符 | 1900–2000 字符（含空格与标点） |
| 附带产出 | 关键词覆盖对照表、未采纳关键词的去向说明 |
| 语言 | 上架正文纯英文；策略说明可用中文 |

五段固定标题：

```text
Core Product Advantage
Practical Function Design
Material And Specification Details
Application Scenarios
Packaging And Supply Support
```

## 三条硬规则

1. **资料缺失只标待确认。** 不编造参数、认证、专利、产能、客户案例、交期；认证与目标市场匹配且能提供证据时才写入。
2. **字符数用工具实测。** SKILL.md 第 7 节给了 PowerShell 与 `wc -m` 两套命令，标题逐条统计、卖点按五段拼接统计，换行计入。超出区间重写，不交付超限结果。
3. **纯英文上架正文零中文。** 不出现占位符、内部备注、解释性括号；定稿前先把事实问清楚，或交付不依赖该信息的安全版本。

## 安装

把 `alibaba-title-selling-points-generator` 整个目录放进客户端读取 skills 的位置。WorkBuddy 的用户级路径是 `~/.workbuddy/skills/`，Windows 对应 `C:\Users\<用户名>\.workbuddy\skills\`。

Windows PowerShell：

```powershell
git clone https://github.com/WR-art-dot/alibaba-title-selling-points-skill.git
Copy-Item -Recurse .\alibaba-title-selling-points-skill\alibaba-title-selling-points-generator "$env:USERPROFILE\.workbuddy\skills\"
```

macOS / Linux：

```bash
git clone https://github.com/WR-art-dot/alibaba-title-selling-points-skill.git
cp -r alibaba-title-selling-points-skill/alibaba-title-selling-points-generator ~/.workbuddy/skills/
```

不想装到本地，直接把 `alibaba-title-selling-points-generator/SKILL.md` 的内容贴进对话，同样能用。

## 怎么用

触发说法：生成国际站标题、写爆品标题、生成标题矩阵、优化 Listing 标题、生成商品卖点、写 Selling Points / Product Highlights、写详情页卖点、生成发品文案、优化 AI Search 文案。

默认输出标题加卖点。只要标题就说「只要标题」，只要卖点就说「只要卖点」。

输入按四组提供：产品、贸易、信任、市场。完整字段表见 SKILL.md 第 2 节，填写示例见 [`examples/sample-input.md`](examples/sample-input.md)。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── index.html                                        # GitHub Pages 落地页
├── .nojekyll
├── alibaba-title-selling-points-generator/
│   └── SKILL.md                                      # 技能本体
└── examples/
    └── sample-input.md                               # 输入填写示例
```

## 许可

MIT，可自由使用、修改、商用，保留版权声明。
