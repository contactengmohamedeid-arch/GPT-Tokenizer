# GPT-Tokenizer
Byte-pair-encoding (BPE) tokenizers in Python, built while following Andrej Karpathy's tokenizer lesson. Credit: Andrej Karpathy (matches his minbpe project, https://github.com/karpathy/minbpe). Not original work.

- `Base.py`: base Tokenizer class (pair counting, merging, vocabulary, save/load).
- `Basic.py`: BasicTokenizer, BPE on raw bytes (256 byte tokens, learns merges up to the chosen vocabulary size).
- `Regex.py`: RegexTokenizer, splits text with the GPT-4 style regex pattern first, supports special tokens.
- `GPT4.py`: GPT4Tokenizer, reproduces the pretrained `cl100k_base` tokenizer from tiktoken by recovering its merges.
- `Notebooks/assest.ipynb`: companion notebook.

**Needs:** `pip install regex tiktoken`.
