<h1 align="center">Test-time Context Encoding</h1>

<p align="center">
  Yue Wang &nbsp;·&nbsp; Qizhou Wang &nbsp;·&nbsp; Feng Liu &nbsp;·&nbsp; Gang Niu &nbsp;·&nbsp; Masashi Sugiyama &nbsp;·&nbsp; Bo Han
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2610.17686"><img src="https://img.shields.io/badge/arXiv-2610.17686-B31B1B.svg" alt="Paper on arXiv"></a>
  <a href="ced"><img src="https://img.shields.io/badge/Dataset-CED-6042A6.svg" alt="CED dataset"></a>
</p>

Test-time context encoding stores context in temporary weight updates to an off-the-shelf language model. **Addressable Context Encoding (ACE)** pairs each context with a unique identifier that serves as a retrieval cue once the original text and its KV cache are gone.

<p align="center">
  <img src="illustration_input_state.png" width="36%" alt="Standard inference with context in the input">
  &nbsp;&nbsp;
  <img src="illustration_model_state.png" width="44.4%" alt="Test-time context encoding with context stored in the model weights">
</p>

## Context Encoding Diagnostic (CED)

The four tasks below comprise **700 requests**. Each JSONL file contains one record per line.

| Task | Requests | Data |
|---|---:|---|
| Recall | 200 | [Fictional facts and value questions](ced/recall_recognition.jsonl) |
| Recognition | 200 | [Same facts, full-statement requests](ced/recall_recognition.jsonl) |
| Continuation | 200 | [Unanswered factual and arithmetic questions](ced/continuation.jsonl) |
| Counterfact | 100 | [Counterfactual statements and paired questions](ced/counterfact.jsonl) |

**Harder tasks.** Recall-Sequential and Recall-Batch share [30 groups of facts](ced/recall_groups.jsonl) with 90 requests each. Counterfact-Dual requires correct answers to both questions in each Counterfact pair.
