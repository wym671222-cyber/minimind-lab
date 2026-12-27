# [![MiniMind · 大模型交互实验 · MiniMind Interactive LLM Course · 动手做注意力实验](ross-guide/cover.svg)](https://aiross.wang/apps/minimind/)

**[动手做注意力实验 ↗](https://aiross.wang/apps/minimind/)** · [个人主页](https://aiross.wang/projects/minimind) · [GitHub 版](https://wym671222-cyber.github.io/minimind-lab/)

训练时，模型明明拿到了整句话，为什么还得自己猜下一个词？在第 3 课里，把查询位置从中间挪到最后，你会看到一格原本读不到的信息参与了计算。这套 16 课的交互教程从一个词的预测讲起，一路带你走到本地训练。

[![MiniMind · 大模型交互实验界面全览](ross-guide/overview.png)](https://aiross.wang/apps/minimind/)

看学习地图的两行箭头。绿色一行讲模型如何选出下一个词，橙色一行讲猜错后怎样改参数。点「注意力」就能跳到下面的实验。

## 从 2.5 到 3.6，哪一格变了？

1. 进入 L03「注意力怎样利用前文」，在原理实验台找到「当前位置可以看谁，又会取走多少信息」。 [直接打开示例 ↗](https://aiross.wang/apps/minimind/#course=L03)
2. 选「B · 中间一格」，点数字 3。A、B、C 的值分别为 1、3、5。这时 C 的值再大也不会影响结果，看看它分到了多少权重。
3. 先算 1 × 25% + 3 × 75%，再点数字 4 核对，结果是 2.5。
4. 换到「C · 最后一格」，回到第 3 步看新的比例。用 1 × 20% + 3 × 30% + 5 × 50% 算一遍，再到第 4 步核对结果 3.6。

[![MiniMind · 大模型交互实验 · 从 2.5 到 3.6，哪一格变了？](ross-guide/detail.png)](https://aiross.wang/apps/minimind/#course=L03)

右侧有两组数字。上方动画展示「我想训练」中的信息怎样汇合。下方才是这次手算用的三格实验，灰色的 C 被遮住，A 和 B 分别拿到 25% 和 75%。

> 看注意力图时，先问「这个位置能读到谁」，再问「能读到的内容各占多少」。第一问由因果遮罩决定，第二问才轮到匹配分数。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 第一次接触大模型 | 从 L01 的「我想训练自己的小模型」开始，跟着分词、查表和打分，看看模型怎样续写一句话。 |
| 给同学讲注意力 | 把 L03 停在第 3 步，请大家先猜哪一格会被遮住，再手算混合结果。 |
| 准备训练小模型 | 先到 L13 估算设备能承载的模型大小，再决定如何做预训练、微调和验收。 |

### 要先装 Python、下载模型才能跟着做吗？

三格实验在浏览器里就能做。课程后半段如果要真的训练模型，再按训练章节准备代码、环境和数据。

## 使用范围

页面既有教学用的简化数字，也有 MiniMind 的计算记录。上例中的三组数是讲解因果遮罩的教学值。浏览器用于阅读和交互演示，实际训练另需准备上游代码、运行环境、算力与数据。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/minimind-lab/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/minimind-lab.git
cd minimind-lab
site=$(mktemp -d)
ln -s "$PWD/." "$site/minimind-lab"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

解析 index.html 中 id 为 course-data 的 JSON 脚本，按课程 id、title 或 goal 选课，再查看 sections、experiment 与 sources。若有 observations 字段，再核对该课的观察记录。检验 L03 时将查询位置从 B 切至 C，核对最后一步分别得到 2.5 和 3.6。引用数字时注明来自教学演示还是模型记录。

- [index.html](./index.html)　课程地图、内嵌课程数据、分步实验和小测
- [workshop.html](./workshop.html)　独立的 MiniMind 计算练习入口

可检索的任务包括「大模型注意力机制和因果遮罩可视化实验」、「中文 MiniMind 从分词到预训练与监督微调教程」。

interactive transformer attention and causal masking demo · learn token prediction and LLM training with MiniMind

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

课程基于 [jingyaogong/minimind](https://github.com/jingyaogong/minimind)。各课附有相关模型、数据集或训练脚本的参考出处。

**[打开「MiniMind · 大模型交互实验」↗](https://aiross.wang/apps/minimind/)**　·　[个人主页](https://aiross.wang/projects/minimind)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
