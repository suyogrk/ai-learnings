# Understanding tokenization: build your own tokenizer

A hands-on companion notebook for the article [**Tokens: How AI Understands the World**](https://fullstackhub.substack.com/p/tokens-how-ai-understands-the-world) on Full Stack Hub.

[`tokenizer_walkthrough.ipynb`](tokenizer_walkthrough.ipynb) walks through every step:

1. What a language model reads: GPT-2's tokens and token IDs, and the strawberry puzzle
2. Encoding, decoding, special tokens, and why spaces and capitals matter
3. Preparing *Alice's Adventures in Wonderland* with a held-out chapter
4. Byte Pair Encoding by hand
5. Training a byte-level BPE tokenizer, inspecting its merges and vocabulary, testing unseen words
6. Comparing byte-level BPE, WordPiece and Unigram
7. Evaluating: fertility, compression, held-out text and vocabulary size
8. One language's tokenizer in another: English vs Hindi (Devanagari) across four tokenizers

The notebook is saved with its outputs, so you can read it on GitHub without running anything.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate
cd tokenization
pip install -r requirements.txt jupyter
jupyter notebook tokenizer_walkthrough.ipynb
```

Or open it in Google Colab: the first cell installs what it needs.

Runs on a laptop CPU in about a minute. The first run needs a network connection to download the book from Project Gutenberg (ebook #11) and three pretrained tokenizers from the Hugging Face Hub.

**Pin the version:** `tokenizers` 1.0 removed the Python training API, so this uses `tokenizers<1` (tested with 0.23.3).

A tokenizer trained on a single novel is a teaching experiment, not a general-purpose tokenizer.
