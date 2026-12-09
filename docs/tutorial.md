# Try a prompt

1. Open an example on [Lab](https://www.sandbase.ai/lab/prompts/nano-banana-2-1), read its source note and copy the original prompt. Check any reference inputs separately.
2. Open [Nano Banana 2.1](https://www.sandbase.ai/models/google/nano-banana-2.1) for text-to-image, or [Nano Banana 2.1 Edit](https://www.sandbase.ai/models/google/nano-banana-2.1/edit) when the prompt needs an input image. Check current parameters and pricing there.
3. Compare the result with the subject, composition and details you asked for. If you share a comparison, record your settings.

Using the SandBase CLI after connecting your account:

```bash
npx -y @sandbaseai/cli@latest inspect google/nano-banana-2.1
npx -y @sandbaseai/cli@latest run google/nano-banana-2.1 -i '{"prompt":"A retro-inspired illustration in a palette of pink, purple, yellow, orange, and warm off-white, featuring a whimsical skull with flowers blooming from its eye sockets"}' -w -o result.json
```

Image generation is billed. On 2026-12-09 the default 1K output was listed at $0.04 per image; check the model page for current prices. These instructions do not promise exact reproduction.
