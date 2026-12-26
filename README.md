[![MiniMind · 大模型交互实验 · MiniMind Interactive LLM Course](ross-guide/cover.svg)](https://wym671222-cyber.github.io/minimind-lab/)

# MiniMind · 大模型交互实验 · MiniMind Interactive LLM Course

**[在线体验 ↗](https://wym671222-cyber.github.io/minimind-lab/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

模型在预测下一个词时，能从前文读到什么？这套中文交互课程把计算拆成可以暂停、切换输入和手算的步骤。初学者可以跟着 16 课从分词学到训练，授课者也可以单独打开一个实验做演示。

[![MiniMind · 大模型交互实验界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/minimind-lab/)

左侧按模型内部、训练、推理与评估、训练自己的模型分成四个阶段。右侧学习地图把生成一个词与训练一步分别画成一行，点任意环节可跳到对应课程。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 看懂一次预测 | 逐步观察 token 编号、向量、注意力、候选打分与解码。 |
| 检查自己的理解 | 在实验台暂停或单步推进，先算再看结果，用随堂小测找出容易混淆的步骤。 |
| 规划本地训练 | 从 L13 开始估算设备能承载的模型，再按课程练习小样本预训练、监督微调和效果验收。 |

## 使用示例

1. 打开 L03「注意力怎样利用前文」，找到原理实验台的「当前位置可以看谁，又会取走多少信息」。
2. 保留「B · 中间一格」，连点两次「下一步」，观察 A、B、C 三格分别得到 25%、75%、0% 的权重。
3. 再点一次「下一步」，用 1 × 25% + 3 × 75% 验算混合结果 2.5。
4. 把发起查询的位置改成「C · 最后一格」，查看第 4 步，比较第三格参与计算后得到的 3.6。

![MiniMind · 大模型交互实验操作示例](ross-guide/detail.png)

右侧下方的第 3 步里，查询从位置 B 发出，右边的 C 被因果遮罩挡住，分到 0%。上方动画还可以切换输入前文，观察信息怎样汇合。

## 使用范围

页面既有教学用的简化数字，也有 MiniMind 的计算记录。上例中的三组数是讲解因果遮罩的教学值。浏览器用于阅读和交互演示，实际训练另需准备上游代码、运行环境、算力与数据。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/minimind-lab/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/minimind-lab"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

解析 index.html 中 id 为 course-data 的 JSON 脚本，按课程 id、title 或 goal 选课，再查看 sections、experiment 与 sources。若有 observations 字段，再核对该课的观察记录。检验 L03 时将查询位置从 B 切至 C，核对最后一步分别得到 2.5 和 3.6。引用数字时注明来自教学演示还是模型记录。

- [index.html](./index.html)　课程地图、内嵌课程数据、分步实验和小测
- [workshop.html](./workshop.html)　独立的 MiniMind 计算练习入口

可检索的任务包括 「大模型注意力机制和因果遮罩可视化实验」、「中文 MiniMind 从分词到预训练与监督微调教程」。

interactive transformer attention and causal masking demo · learn token prediction and LLM training with MiniMind

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

课程基于 [jingyaogong/minimind](https://github.com/jingyaogong/minimind)。各课附有相关模型、数据集或训练脚本的参考出处。
