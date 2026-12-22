# zCore

zCore is the Z-family foundational unit collection for Object Pascal application builds. This repository keeps only the core foundation units and does not include networking, imaging or AI modules. Source code lives under `src/`.

## Copyright and license

The source in this repository was written or assembled by Lao Zhang (PassByYou888) and is released under the **MIT License** in [`LICENSE`](LICENSE) (Copyright (c) 2026 Lao Zhang). Keep the copyright and license notices when redistributing.

The repository includes or adapts the following third-party components, whose original copyrights and licenses remain with their respective owners and are not replaced by the root MIT notice:
- JsonDataObjects (`src/Z.Delphi.JsonDataObjects.pas`): MIT, Copyright (c) 2015-2016 Andreas Hausladen.
- MD5 assembly (`src/Z.MD5.pas`, `Z.MD5_32.asm`, `Z.MD5_64.asm`, etc.): public work of Peter Sawatzki / Maxim Masiutin, MPL-2.0 or LGPL-3.0-or-later dual license.
- Blowfish (`src/Z.Cipher.imp_TBlowfish.inc`): mbed TLS port, Apache-2.0, Copyright (c) ARM Limited.
- Serpent (`src/Z.Cipher.imp_TSerpent.inc`): Serpent reference implementation port; no explicit upstream license text is attached, listed as a residual risk.
- AES and Int128 (`src/Z.AES.pas`, `src/Z.Int128.pas`): retain historical attribution notes to EldoS / Alexander Ionov and eStreamSoftware/delphi-int128 respectively; verify their attribution and license status.
- Snappy (`src/Z.Snappy_Pas.pas`): pure-Pascal implementation of the Google Snappy algorithm; the reference algorithm is BSD-3-Clause.

Verify the specific license terms before use or redistribution; evaluate or replace components lacking explicit license texts. This project is provided "as is", without patent or title warranties; this section is not legal advice.

---

## Technology Systems

Classified by source files:

- Core Library (S01)
- Script Engine & Pascal VM (S08)

## Code Statistics

- Code lines (non-empty, non-comment): 169,482
- Physical lines: 213,132
- Code files: 133
- Language breakdown: Pascal 169,067 (99.8%); ASM 415 (0.2%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and an average of 1.5 failed attempts (1 success + 1.5 failed retries = 2.5 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.

- Source size: about 2,056,380 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 25,704,750 input tokens, about 10,281,900 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥509 ($71.68)
- Claude (Claude Sonnet 5.5/5.6): about ¥1,095 ($154)
- GPT (GPT-6.2 Sol): about ¥1,095 ($154)
