# Corentin Gaspart

**Builder of [papertight](https://github.com/cgaspart/papertight) · Lead Go & Python Engineer · Self-hosted AI** (Paris / Remote)

I build open-source document AI tools, backend systems, and trading infrastructure. Right now I'm focused on **papertight**, an AGPL-3.0 self-hosted document workspace for freelancers and small businesses.

### Currently building
- **[papertight](https://github.com/cgaspart/papertight)** ([papertight.app](https://papertight.app) · [live demo](https://papertight.app/demo)): open-source, 100% local AI document workspace (AGPL-3.0, Docker Compose). Reads invoices (including Factur-X / ZUGFeRD), contracts, bank statements, emails, and scans with Ollama/vLLM, Docling CPU OCR, and Harrier embeddings via `llama.cpp`, matches bank payments to invoices, and answers questions with one-click citations back to the highlighted passage.
- **[paddleocr-vl-docker](https://github.com/cgaspart/paddleocr-vl-docker)**: PaddleOCR-VL 1.8 + vLLM + PaddleX serving in a single offline Docker image with weights baked in.
- **[openGPU](https://github.com/cgaspart/openGPU)**: CLI that compares live spot and on-demand GPU rental prices across Vast.ai, RunPod, AWS, GCP, Azure, and Verda.

### Trading systems
- **[HL-Delta](https://github.com/cgaspart/HL-Delta)**: delta-neutral funding-rate bot for Hyperliquid. Holds spot long and perp short, picks coins by funding yield, rotates positions and rebalances. Includes a REST API and a React dashboard.
- **[HL-stableMM](https://github.com/cgaspart/HL-stableMM)**: market maker for the USDHL/USDC stablecoin pair, with inventory control, a grid strategy and a live PnL dashboard.
- **[hyperliquid-python-sdk #56](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/pull/56)**: added vault USD transfers to the official SDK (merged).

### Go
- **[ringover/nulltype](https://github.com/ringover/nulltype)**: added jsoniter support, `omitempty`, CSV (un)marshalling and an `IsEmpty` fix with tests to a production nullable-types library (merged).

### Systems programming (École 42, 2017-2018)
- **[42sh](https://github.com/jjaniec/42sh)**: POSIX shell in C, written as a team of four with only raw syscalls and termcaps allowed. I built **tab autocompletion** (interactive menu, key handling), the **PATH hash table**, and the **POSIX `cd` builtin** (`-L`/`-P`, symlinks, `cd -`), plus `echo` and the git-aware prompt.
- **[ft_select](https://github.com/cgaspart/ft_select)**, **[mini_shell](https://github.com/cgaspart/mini_shell)**, **[ft_ls](https://github.com/cgaspart/ft_ls)**: solo C projects covering termios/termcaps UI, process management and filesystem traversal.

### Stack
Go · Python · TypeScript · C · Solidity (Docker, PostgreSQL + pgvector, FastAPI, React, llama.cpp, WebSockets, EVM)
