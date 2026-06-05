# Chordal-Knitted Sparse Attention

**11× compression with guaranteed connectivity — every token reaches any other in ≤2 hops.**

* **📖 Article [RU]:** [Theory and Implementation Details](https://synthcore.org/hordalno-vyazanoe-vnimanie-11x-szhatie-s-garantiej-svyaznosti/)
* **📺 Video Explanation [RU]:**
[![Chordal-Knit Attention](https://img.youtube.com/vi/iKbTx_okPsc/maxresdefault.jpg)](https://youtu.be/iKbTx_okPsc)

## Key Result

| N tokens | Full edges | Knitted edges | Compression | Max hops |
|:---:|:---:|:---:|:---:|:---:|
| 64 | 4,032 | 1,984 | 2.0× | 2 |
| 128 | 16,256 | 3,719 | 4.4× | 2 |
| 256 | 65,280 | 8,960 | 7.3× | 2 |
| **512** | **261,632** | **23,340** | **11.2×** | **2** |

**All graphs are chordal and connected.** Compression grows with sequence length.

## How It Works

The attention mask uses a **window + log-grid** pattern:

1. **Local window** of size w = √n — captures local dependencies
2. **Long-range chords** at stride skip = n / (4·log₂n) — ensures ≤2-hop connectivity
3. **Chordal property** — no chordless cycles >3, guaranteed by construction

This is NOT random sparsity — it's a **structured graph** with provable properties. Any token can reach any other in ≤2 hops through window + long-range combination.

## Quick Start

```bash
python test_chordal.py
```

Outputs compression ratios and connectivity guarantees for n = 64, 128, 256, 512.

## Files

- `test_chordal.py` — Chordal graph construction + perfect elimination ordering verification
- `test_results.json` — Compression ratios and hop distances

## License

MIT
