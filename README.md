# Anthropic Art

A Codex skill for creating original Anthropic-inspired conceptual illustrations with muted color fields, expressive hand-drawn black linework, warm off-white forms, and sparse human-centered technology metaphors.

一个用于生成原创 Anthropic-inspired 概念插画的 Codex skill：柔和色块、富有表现力的黑色手绘线条、暖白形体，以及克制的人本科技隐喻。

## Examples / 示例

These six nature symbols were generated with this skill.

以下六个自然符号由本 skill 生成。

<table>
  <tr>
    <td align="center"><img src="assets/examples/nature-symbols/sun.png" width="220" alt="Hand-drawn sun" /><br><sub><b>Sun / 日</b></sub></td>
    <td align="center"><img src="assets/examples/nature-symbols/moon.png" width="220" alt="Hand-drawn moon" /><br><sub><b>Moon / 月</b></sub></td>
    <td align="center"><img src="assets/examples/nature-symbols/star.png" width="220" alt="Hand-drawn star" /><br><sub><b>Star / 星</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/examples/nature-symbols/tree.png" width="220" alt="Hand-drawn tree" /><br><sub><b>Tree / 树</b></sub></td>
    <td align="center"><img src="assets/examples/nature-symbols/fish.png" width="220" alt="Hand-drawn fish" /><br><sub><b>Fish / 鱼</b></sub></td>
    <td align="center"><img src="assets/examples/nature-symbols/fire.png" width="220" alt="Hand-drawn fire" /><br><sub><b>Fire / 火</b></sub></td>
  </tr>
</table>

## Install / 安装

```bash
git clone https://github.com/Harvey-Wen/anthropic-art.git ~/.codex/skills/anthropic-art
```

Restart Codex after installation so it can discover the skill.

安装后重启 Codex，以便发现该 skill。

## Usage / 使用

```text
Use $anthropic-art to create a square conceptual illustration about human-centered AI.
```

```text
使用 $anthropic-art 为“协作与成长”生成一张横向概念插画。
```

The skill selects a compact visual metaphor, generates a finished raster image, and performs a focused line-quality check.

该 skill 会选择一个紧凑的视觉隐喻，生成最终栅格图，并执行一次聚焦的线条质量检查。

## Structure / 目录

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── prompt-recipes.md
│   └── visual-language.md
└── assets/
    └── examples/
        └── nature-symbols/
```

## License

[MIT](LICENSE)
