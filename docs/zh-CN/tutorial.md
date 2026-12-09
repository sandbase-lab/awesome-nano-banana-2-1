# 使用教程

1. 在 [Lab](https://www.sandbase.ai/lab/prompts/nano-banana-2-1) 打开案例，阅读来源说明并复制原始提示词。参考输入图与结果图分别核对。
2. 纯文字生图打开 [Nano Banana 2.1](https://www.sandbase.ai/models/google/nano-banana-2.1)；提示词需要输入图时使用 [Nano Banana 2.1 Edit](https://www.sandbase.ai/models/google/nano-banana-2.1/edit)。在模型页确认当前参数和价格。
3. 对照你要求的主体、构图和细节检查结果。如需分享对比，请记录你的参数。

连接账号后，也可以使用 SandBase CLI：

```bash
npx -y @sandbaseai/cli@latest inspect google/nano-banana-2.1
npx -y @sandbaseai/cli@latest run google/nano-banana-2.1 -i '{"prompt":"A retro-inspired illustration in a palette of pink, purple, yellow, orange, and warm off-white, featuring a whimsical skull with flowers blooming from its eye sockets"}' -w -o result.json
```

生图单独计费。2026-12-09 默认 1K 输出标价为每张 $0.04，请以模型页的当前价格为准。本教程不承诺完全复现。
