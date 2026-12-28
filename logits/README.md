# Logits: the mathematics behind how AI makes decisions

Companion notebook for [**Logits: The Mathematics Behind How AI Makes Decisions**](https://fullstackhub.substack.com/p/logits-the-mathematics-behind-how) on Full Stack Hub.

[`logits_walkthrough.ipynb`](logits_walkthrough.ipynb) covers:

1. Probability, odds, log-odds and the sigmoid; a toy logistic-regression spam filter
2. Logits in neural networks: softmax, why logit gaps are log-odds, and why only differences matter
3. GPT-2's real next-token logits for *"The quick brown fox jumped over the lazy"*
4. Temperature and eight decoding methods (greedy, beam search, top-k, top-p, min-p, repetition penalty, constrained output, sampling)
5. What `repetition_penalty=1.05` actually does, and why it depends on the absolute size of the logits

The notebook is saved with its outputs, so you can read it on GitHub without running anything.

## Run it

```bash
cd logits
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook logits_walkthrough.ipynb
```

Or open it in Google Colab: the first cell installs what it needs.

Runs on a laptop CPU. The first run downloads GPT-2 (about 550 MB) from the Hugging Face Hub. Tested with torch 2.16 and transformers 5.27; sampled continuations can differ with other versions.
