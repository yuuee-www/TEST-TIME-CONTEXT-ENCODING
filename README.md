<h1 align="center">
  <img src="assets/ttec-authors.gif" width="100%" alt="Test-Time Context Encoding, by Yue Wang, Qizhou Wang, Feng Liu, Gang Niu, Masashi Sugiyama, and Bo Han. The University of Melbourne, Hong Kong Baptist University, RIKEN AIP, and The University of Tokyo. The model answers a question after the original context has been removed.">
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2610.17686"><img src="https://img.shields.io/badge/arXiv-2610.17686-C4122F.svg" alt="Paper on arXiv"></a>
  <a href="dataset/ced"><img src="https://img.shields.io/badge/Dataset-CED-075DEA.svg" alt="CED dataset"></a>
</p>

<p align="center">
  <a href="#goal">Goal</a> &nbsp;•&nbsp;
  <a href="#analysis">Analysis</a> &nbsp;•&nbsp;
  <a href="#method">Method</a> &nbsp;•&nbsp;
  <a href="#ced">CED</a> &nbsp;•&nbsp;
  <a href="#real-world">Real-World</a> &nbsp;•&nbsp;
  <a href="#citation">Citation</a>
</p>

<a id="goal"></a>
<h3><img src="assets/title-goal.svg" width="100%" alt="Goal"></h3>

We want to remove context from the input and encode it into the model weights instead. The encoded model should respond **as if the context were still in the input**.

<p align="center">
  <img src="assets/advantages.svg" width="100%" alt="Off-the-shelf. Before: Titans: train a new model. Ours: Use the LLM's own ability. Raw context. Before: Distillation: costly Q&amp;As. Ours: Low test-time cost. Context-free input. Before: TTT: capped by the window. Ours: No context window limit.">
</p>

<a id="analysis"></a>
<h3><img src="assets/title-analysis.svg" width="100%" alt="Analysis"></h3>

Once we encode the context into the model, we would expect the model to know how to use it, since the knowledge is already there. However, we found that this does not work in practice.

This may seem weird, but we find similar cases in a comparison we are all familiar with: in-context learning vs. SFT ([Lampinen et al.](https://arxiv.org/abs/2505.00661)).

<p align="center">
  <img src="assets/why.svg" width="100%" alt="With one example, in-context learning knows how to use it, while SFT fails once the question changes. SFT needs many variants of the example before the model knows how to use it.">
</p>

The reason is that, for in-context learning, the original example is still there, and the model only needs to look it up. This is a **retrieval** problem. SFT puts the example into the weights, where the model only **memorizes** the example itself but cannot generalize, so it does not know how to use it. The same happens to our encoded context.

<a id="method"></a>
<h3><img src="assets/title-method.svg" width="100%" alt="Method"></h3>

So how can we turn pure memorization into **retrieval**? We propose <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-full.svg" height="22" align="absmiddle" alt="Addressable Context Encoding (ACE)"></a>.

During encoding, we give each context a <img src="assets/uid.svg" height="22" align="absmiddle" alt="unique identifier (UID)"> and train the model to recall the context from its <img src="assets/uid-short.svg" height="22" align="absmiddle" alt="UID">. At inference, we remove the context and put the same <img src="assets/uid-short.svg" height="22" align="absmiddle" alt="UID"> in front of the question. Since the <img src="assets/uid-short.svg" height="22" align="absmiddle" alt="UID"> is tied to the context during encoding, **it works as a key that the model uses to look the context up**.

<p align="center">
  <img src="assets/method.svg" width="100%" alt="Basic paradigm: train on the context alone; given only the question, nothing is recalled and the answer is USD, which is wrong. ACE: train the model to map the UID to the context; given the UID and the question, the model recalls the context and answers Zambian kwacha, which is correct.">
</p>

<a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-plus.svg" height="22" align="absmiddle" alt="ACE+"></a> further adds **prompting**, a short instruction during inference that tells the model how to use the context identified by the <img src="assets/uid-short.svg" height="22" align="absmiddle" alt="UID">.

<a id="ced"></a>
<h3><img src="assets/title-ced.svg" width="100%" alt="CED Results"></h3>

We propose **Context Encoding Diagnostic (CED)**, a controlled benchmark that tests different abilities of <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> and <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-plus.svg" height="22" align="absmiddle" alt="ACE+"></a>: **Recall** (answer from the context), **Recognition** (repeat the context), **Continuation** (answer an encoded question), **Counterfact** (follow the context over prior knowledge), and **Retention** (keep prior knowledge, tested on MMLU). The data is in [`dataset/ced/`](dataset/ced).

We tested <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> and <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-plus.svg" height="22" align="absmiddle" alt="ACE+"></a> on CED. Both are much better than the basic paradigm at using the encoded context. The average accuracy of <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> is **more than 4 times** as high for all three models, and about **10 times** as high for Qwen3.5-4B. On Retention, all methods stay close to the original model.

<p align="center">
  <img src="assets/results-radar.svg" width="88%" alt="Accuracy (%) on the five CED tasks for Qwen3.5-4B, 9B, and 27B, comparing standard inference, the basic paradigm, ACE, and ACE+. Each axis runs from 0 at the center to 100 at the outer pentagon.">
</p>

<details>
<summary><picture><img src="assets/how-to-run.svg" height="25" align="absmiddle" alt="How to run"></picture></summary>
<br>

```bash
# Example: ACE on Recall and Recognition with Qwen3.5-4B
python source_code/run.py \
  --model Qwen/Qwen3.5-4B \
  --data dataset/ced/recall_recognition.jsonl \
  --method ace \
  --out runs/ced/ace

# --method: basic, ace, or ace+
# --data:   recall_recognition.jsonl, continuation.jsonl, or counterfact.jsonl in dataset/ced/
```

</details>

<a id="real-world"></a>
<h3><img src="assets/title-realworld.svg" width="100%" alt="Real-World Results"></h3>

We tested <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> and <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-plus.svg" height="22" align="absmiddle" alt="ACE+"></a> on three real-world tasks: <img src="https://cdn.simpleicons.org/github/181717/f0f6fc" height="16" align="absmiddle" alt="GitHub"> [needle in a haystack (NIAH)](https://github.com/NVIDIA/RULER), <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" height="18" align="absmiddle" alt="Hugging Face"> [code completion (LCC)](https://huggingface.co/datasets/zai-org/LongBench), and <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" height="18" align="absmiddle" alt="Hugging Face"> [news summarization (MultiNews)](https://huggingface.co/datasets/zai-org/LongBench). We used two families of models: <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" height="18" align="absmiddle" alt="Hugging Face"> Qwen3.5 ([4B](https://huggingface.co/Qwen/Qwen3.5-4B), [9B](https://huggingface.co/Qwen/Qwen3.5-9B), and [27B](https://huggingface.co/Qwen/Qwen3.5-27B)) and <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" height="18" align="absmiddle" alt="Hugging Face"> Muse-Glimmer ([30B](https://huggingface.co/meta-models/Muse-Glimmer-30B)). The Qwen3.5 results are shown below.

On NIAH-1, <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> reaches **at least 91%** for all three Qwen3.5 models. On the harder NIAH-2 and NIAH-3, the basic paradigm gets **at most 9%**, while <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> reaches **up to 58%**. On LCC and MultiNews, both <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace.svg" height="22" align="absmiddle" alt="ACE"></a> and <a href="https://arxiv.org/abs/2610.17686"><img src="assets/ace-plus.svg" height="22" align="absmiddle" alt="ACE+"></a> are **better than the basic paradigm** for all three models.

<p align="center">
  <img src="assets/realworld-radar.svg" width="88%" alt="Scores on NIAH-1, NIAH-2, NIAH-3, LCC, and MultiNews relative to standard inference, for Qwen3.5-4B, 9B, and 27B, comparing the basic paradigm, ACE, and ACE+.">
</p>

<details>
<summary><picture><img src="assets/how-to-run.svg" height="25" align="absmiddle" alt="How to run"></picture></summary>
<br>

```bash
# Example: ACE on NIAH-2 with Qwen3.5-4B
python source_code/run.py \
  --model Qwen/Qwen3.5-4B \
  --data path/to/niah_single_2.jsonl \
  --method ace \
  --out runs/niah_2/ace

# --method: basic, ace, or ace+
# --data:   path/to/lcc.jsonl for LCC, or path/to/multi_news.jsonl for MultiNews
```

</details>

<a id="citation"></a>
<h3><img src="assets/title-citation.svg" width="100%" alt="Citation"></h3>

```bibtex
@inproceedings{wang2027testtime,
  title     = {Test-time Context Encoding},
  author    = {Wang, Yue and Wang, Qizhou and Liu, Feng and Niu, Gang and Sugiyama, Masashi and Han, Bo},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```

<p align="center">
  <a href="https://hits.sh/github.com/yuuee-www/TEST-TIME-CONTEXT-ENCODING/"><img src="https://hits.sh/github.com/yuuee-www/TEST-TIME-CONTEXT-ENCODING.svg?label=views&amp;color=075dea&amp;labelColor=0b192e" alt="Page views"></a>
</p>
