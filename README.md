# Agent_auto_research

面向计算生物学的 Codex Skill。发现一个显著现象后，继续寻找能区分不同解释的证据，直到能够说明结论、反例和适用范围。

## 快速使用

把仓库中的 [mechanism-discovery](mechanism-discovery/) 整个目录复制到研究项目的 `.agents/skills/` 下，保留子目录结构。也可以在项目根目录执行以下命令安装到尚未使用的目录。

```bash
mkdir -p .agents/skills
git clone https://github.com/yuanlizhanshi/Agent_auto_research.git .agents/skills/Agent_auto_research
```

在 Codex 中调用 `$mechanism-discovery`，并说明数据位置、允许的操作和研究目标。

> 使用 $mechanism-discovery 接续当前项目。先复算主发现，提出最有竞争力的替代解释，写出两者预测不同的条件，再实际执行判别检验。优先利用已有数据，保留反证，交付可复算的核心图表和简短研究故事。

## 每轮如何推进

1. 复算效应量，检查重复单位、批次、选择偏差和检测能力。
2. 检索最接近的论文，确定新问题和竞争解释。
3. 在查看留出数据前记录预测，选择最能改变判断的分析。
4. 执行检验并寻找反例。根据证据保留、收窄或放弃假说。
5. 用独立数据挑战主张，记录研究日志和复算入口。

如果现有数据无法区分机制，报告仍然成立的数量界限和缺少的观测。Skill 在当前任务授权与资源范围内运行，跨会话依靠项目日志接续。

## 阅读与示例

- [完整工作流程及停止条件](mechanism-discovery/SKILL.md)
- [五种机制检验、论文 DOI 与案例](mechanism-discovery/references/designs.md)
- [可复制的任务提示词](examples.md)
