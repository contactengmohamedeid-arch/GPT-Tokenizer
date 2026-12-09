# 🔤 GPT-Tokenizer

**A hands-on tour of byte-level BPE tokenization in Python.**

This repository follows along with Andrej Karpathy's [minbpe tokenizer lesson](https://github.com/karpathy/minbpe). It is an educational implementation, with credit to the original project and lesson.

## Tokenizers in this repo

| File | Class | What it does |
|---|---|---|
| `Basic.py` | `BasicTokenizer` | Learns byte-pair merges directly from UTF-8 bytes |
| `Regex.py` | `RegexTokenizer` | Splits text with a GPT-style pattern and supports special tokens |
| `GPT4.py` | `GPT4Tokenizer` | Reconstructs the `cl100k_base` merges using the `tiktoken` package |
| `Base.py` | `Tokenizer` | Shared vocabulary, save/load, and byte rendering helpers |

The basic tokenizer starts with the 256 possible byte values, then learns merges from a training text. The GPT-4 tokenizer is pretrained; it is not trained from scratch by this code.

## Install

Requires **Python 3** plus two packages:

```bash
pip install regex tiktoken
```

## Quick example

Train a small tokenizer, then encode and decode a string:

```python
from Basic import BasicTokenizer

tokenizer = BasicTokenizer()
tokenizer.train("low lower lowest newer wider", vocab_size=270)

text = "lower"
token_ids = tokenizer.encode(text)

print(token_ids)
print(tokenizer.decode(token_ids))
```

Try the pretrained `cl100k_base` wrapper:

```python
from GPT4 import GPT4Tokenizer

tokenizer = GPT4Tokenizer()
token_ids = tokenizer.encode("Tokenization turns text into tokens.")
print(token_ids)
print(tokenizer.decode(token_ids))
```

## Learn more

- [Andrej Karpathy's minbpe](https://github.com/karpathy/minbpe)
- [OpenAI's tiktoken](https://github.com/openai/tiktoken)

This project is for learning and experimentation; it is not the official `tiktoken` package.
