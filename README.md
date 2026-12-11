# franco: GGUF weights

The on-device AI of [P.AI 3](https://github.com/SliestRaptor/persona-ai-3): Gemma 4 without the
refusal layer (Heretic by llmfan46), quantized to GGUF Q5_K_M for llama.cpp.

| File | Base | Release | Size | SHA-256 |
|---|---|---|---|---|
| `franco-pc-Q5_K_M.gguf` | Gemma 4 E4B (`llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic`) + role-play LoRA | `v1.1.0` | 5.72 GB | `502302604861f4d6f5efb11ff0512495f19c6afc899974e8b68df24995bdd12b` |
| `franco-celular-Q5_K_M.gguf` | Gemma 4 E2B (`llmfan46/gemma-4-E2B-it-ultra-uncensored-heretic`) | `v1.0.0` | 3.63 GB | `53d9725a751b53aafa7bc5909c9338cbac25283213978e7f3f3f8d45db9b8881` |

The files are in the [releases](https://github.com/SliestRaptor/franco-modelos/releases), split into
parts of up to 1900 MiB (GitHub takes at most 2 GiB per file). P.AI 3 downloads and joins them by itself.
To join them by hand on Windows:

```
copy /b franco-pc-Q5_K_M.gguf.part1 + franco-pc-Q5_K_M.gguf.part2 + franco-pc-Q5_K_M.gguf.part3 franco-pc-Q5_K_M.gguf
```

Then check the SHA-256 against the table (or `SHA256SUMS.txt` in the release).

## Versions

- **v1.1.0:** new franco PC, fine-tuned with a merged LoRA for role-play and adult fiction (stays in
  character, no warnings in the middle of a scene). It refuses sexual content involving minors in character,
  even inside a scene. franco celular did not change: it stays in v1.0.0.
- **v1.0.0:** first release, both models (the franco PC there is the one before the LoRA).

## What it is and is not

- A model with almost no refusals: it writes nearly whatever it is asked, and it makes things up,
  especially numbers and facts. It is meant for fiction between adults, not for anything real.
- Recommended sampling: temperature 1.0, top-p 0.95, top-k 64, thinking off.
- In P.AI 3, the app adds its own rules around it (including a hard lock against any sexual content
  involving minors). Do not rely on the weights alone for that.

## License

Apache 2.0, the license of Gemma 4 and of the Heretic models. See `LICENSE` and `NOTICE`.
