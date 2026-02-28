# BPE Tokenizer in Rust

The same subword tokenization algorithm used by GPT — built from scratch in Rust.

## What it does
Learns to merge frequent character pairs from a corpus, then uses those merges to tokenize unseen words into meaningful subword units.

## Example output
```
Merge 1: ("e", "s")
Merge 2: ("es", "t")
...
Merge 9: ("low", "</w>")

Tokenizing unseen words:
'lowest' → ["low", "est</w>"]
'low'    → ["low</w>"]
```

## Why this matters
GPT doesn't tokenize word by word. It uses BPE to break text into subword pieces — so "lowest" becomes ["low", "est"] even if it was never seen during training.

## Run it
```bash
cargo run
```

## Built with
- Rust (first time using it)
- Zero external dependencies
