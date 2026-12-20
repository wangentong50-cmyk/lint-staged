---
'lint-staged': patch
---

Account for quotes around file paths containing whitespace when estimating command length for chunking, so batches stay within the Windows `cmd.exe` command-line limit.
