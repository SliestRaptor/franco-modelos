# franco: GGUF weights

The on-device AI of [P.AI 3](https://github.com/SliestRaptor/persona-ai-3): Gemma 4 without the
refusal layer (Heretic by llmfan46), quantized to GGUF Q5_K_M for llama.cpp.

| File | Base | Size | SHA-256 |
|---|---|---|---|
| `franco-pc-Q5_K_M.gguf` | Gemma 4 E4B (`llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic`) | 5.75 GB | `29dfb85974769ba248833ec73538a4fbe9c88cbbec25267bcf2e18e83c8e10be` |
| `franco-celular-Q5_K_M.gguf` | Gemma 4 E2B (`llmfan46/gemma-4-E2B-it-ultra-uncensored-heretic`) | 3.63 GB | `53d9725a751b53aafa7bc5909c9338cbac25283213978e7f3f3f8d45db9b8881` |

The files are in the [releases](https://github.com/SliestRaptor/franco-modelos/releases), split into
parts of up to 1900 MiB (GitHub takes at most 2 GiB per file). P.AI 3 downloads and joins them by itself.
To join them by hand on Windows:

```
copy /b franco-pc-Q5_K_M.gguf.part1 + franco-pc-Q5_K_M.gguf.part2 + franco-pc-Q5_K_M.gguf.part3 franco-pc-Q5_K_M.gguf
```

Then check the SHA-256 against the table (or `SHA256SUMS.txt` in the release).

## What it is and is not

- A model with no refusals: it writes whatever it is asked, and it makes things up, especially numbers and
  facts. It is meant for fiction between adults, not for anything real.
- Recommended sampling: temperature 1.0, top-p 0.95, top-k 64, thinking off.
- In P.AI 3, the app adds its own rules around it (including a hard lock against any sexual content
  involving minors). The weights alone have none of that.

## License

Apache 2.0, the license of Gemma 4 and of the Heretic models. See `LICENSE` and `NOTICE`.
