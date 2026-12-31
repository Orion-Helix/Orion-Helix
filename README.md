# 任宇杰 · Yujie Ren

香港理工大学 · 智能体系统理学硕士在读  
关注多模态模型后训练、强化学习与智能体。

我喜欢从一次具体的失败入手，用对照实验找出模型在哪一步出了错。

### [SPA-Recover](https://github.com/Orion-Helix/spa-recover) · 学会新应用后，智能体还会操作旧应用吗？

我把文件管理器的多选策略迁移到通讯录。用 6 张截图做 LoRA 微调后，Android 模拟器上的通讯录任务成功率从 **7/12 提升到 11/12**。另在 216 条旧任务路径上做离线对照，加入经验回放后，失效路径从 **11 条减至 1 条**。

[跨应用迁移](https://github.com/Orion-Helix/spa-recover/blob/main/v37/README.md) · [回放消融](https://github.com/Orion-Helix/spa-recover/blob/main/results/ablation.csv) · [模拟器记录](https://github.com/Orion-Helix/spa-recover/blob/main/results/device.csv)

### [K12 Math VLM](https://github.com/Orion-Helix/k12-math-vlm) · 模型写出 `1+2=4`，是看错了图，还是算错了数？

我用原图、错图和去图对照检查模型是否依赖图像，再复算它生成的算式。在 **192 道合成题**上，混合 SFT 模型带步骤作答命中 **96 道**，程序复算同一批输出后命中 **180 道**。五组采样实验中，GRPO 和 GSPO 都没有带来稳定提升。

[逐题输出](https://github.com/Orion-Helix/k12-math-vlm/blob/main/results/sft.csv) · [策略训练记录](https://github.com/Orion-Helix/k12-math-vlm/blob/main/results/runs.jsonl) · [复现步骤](https://github.com/Orion-Helix/k12-math-vlm/blob/main/docs/training.md)

### 检索与应用

| 项目 | 我解决的问题 |
| --- | --- |
| [Document RAG](https://github.com/Orion-Helix/document-rag) | 对比多份研报时，统一数值单位，把结论追溯到原文段落。 |
| [OpsPilot](https://github.com/Orion-Helix/opspilot) | 从故障现象检索运维手册，核对多来源记录，标出仍然缺失的证据。 |
| [品牌舆情与自动质检](https://github.com/Orion-Helix/multichannel-brand-sentiment) | 一条评论提及多个品牌时，分别判断情感并保留对应原句。 |
| [图文内容安全审核](https://github.com/Orion-Helix/content-safety-review) | 结合 OCR、图片和上下文，区分违规引导与用户转述。 |
