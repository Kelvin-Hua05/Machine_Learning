**100 marks in total (15% final grade)**
 
# Assignment 4: From Attention to Alignment
 
**Due Date:** 19 Dec. (by 11:59 pm)
 
## Assignment Overview
 
- **Objectives:** You will work through the attention mechanism and the pre-training objective by hand, then post-train a real open-source model into an instruction follower.
- **Constraints:**
  1. Part I is done by hand (show your working). Part II may use Hugging Face `transformers`, `datasets`, `peft` and `trl`.
  2. Use only open-source models and data downloaded from Hugging Face; no paid APIs (OpenAI, Anthropic, Gemini). Everything must run on a free Colab T4 (15 GB) or a 3090. For models above ∼1B parameters, use 4-bit quantization (`BitsAndBytesConfig`).
  3. Fix all random seeds to 0, keep all notebook outputs, and use the data splits announced on e3. TA baseline numbers for Part II are posted on e3; evaluate the held-out test set only once.
- **General Instructions:** Two compulsory components:
  1. Part I: Attention and Pre-training by Hand (35 Points)
  2. Part II: Post-training a Pretrained Model (65 Points)
- **Submission Guidelines:** Submit through the e3 system:
  1. `A4_[ID].zip`: your notebook(s) with all outputs. Use separate notebooks for the finetuning model and the judge model in Part II to avoid GPU-memory (OOM) residue.
  2. `A4_[ID].pdf`: your Part I solutions, every requested table and plot, your written analysis, and viewable links to your Colab notebook(s).
- **Late Submission Policy:**
  1. 25% penalty: From 15 minutes to 1 day late
  2. 50% penalty: From 1 day to 2 days late
  3. 100% penalty: More than 2 days late
---
 
## Part I: Attention and Pre-training by Hand [35 marks]
 
Before trusting a model with a billion parameters, every engineer traces one sequence through a single attention head and one pre-training step by hand. Round all values to four decimal places and show your working.
 
**Setup.** A decoder-only block maps token embeddings $X \in \mathbb{R}^{L \times d}$ with
 
$$\mathrm{Attn}(Q, K, V) = \mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)V, \qquad Q = XW_Q,\ K = XW_K,\ V = XW_V,$$
 
where $M$ is the causal mask ($M_{ij} = -\infty$ for $j > i$, else $0$), and the softmax is taken over each row.
 
1. **Shapes and parameters (5 points).** A decoder block has query/key/value/output projections $W_Q, W_K, W_V, W_O$ (each in $\mathbb{R}^{d \times d}$, with a bias), two LayerNorms (each with a scale and a shift), and a position-wise FFN $d \to d_{ff} \to d$ (two affine layers). Give the parameter count of one block as a formula in $d, d_{ff}$, then count the whole model for $d=64$, $n_{head}=4$, $d_{ff}=256$, $n_{layer}=2$, vocabulary $V=2000$, context length $L=64$, learned positional embeddings, a final LayerNorm, and a weight-tied LM head (no separate output matrix or bias).
2. **One attention head, by hand (10 points).** Take $L = 3$, $d_k = 2$, and (projections already applied)
   $$Q = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad K = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad V = \begin{pmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{pmatrix}.$$
   Compute the scaled scores $QK^\top/\sqrt{d_k}$, apply the causal mask, take the row-wise softmax to get the attention matrix $P$, and compute the output $PV$. Then state what the output of position 1 would be without the mask, and explain in one sentence why the causal mask is required when pre-training a language model with a next-token objective.
3. **Scaling and position (5 points).** (i) Explain why the scores are divided by $\sqrt{d_k}$: what happens to the softmax if $d_k$ is large and this factor is removed? (ii) Sinusoidal positional encodings are $PE(p, 2i) = \sin(p/10000^{2i/d})$, $PE(p, 2i+1) = \cos(p/10000^{2i/d})$. For $d = 4$, compute $PE(0)$, $PE(1)$, $PE(2)$, and explain why some position signal is needed even though the block already uses a causal mask.
4. **The pre-training objective, by hand (10 points).** A character LM with vocabulary $\{a, b, c\}$ is teacher-forced on one sequence. At three positions it outputs the logits below, and the next-token targets are $b, c, a$ (indices 1, 2, 0):
   pos 1: $(2.0, 1.0, 0.0)$, pos 2: $(0.0, 2.0, 1.0)$, pos 3: $(1.0, 0.0, 2.0)$.
   (i) Compute the softmax at each position and the probability it assigns to the target. (ii) Compute the mean next-token cross-entropy $J = -\frac{1}{T}\sum_t \ln p_t(\text{target})$ (natural log) and the perplexity $\exp(J)$. (iii) Explain in one or two sentences what "teacher forcing" means and why the target sequence is the input sequence shifted left by one position.
5. **Connections (5 points).** (i) Attention computes $\sum_j P_{ij} v_j$ with $P_{ij} \propto \exp(q_i^\top k_j/\sqrt{d_k})$. Relate this to a kernel-weighted average / soft nearest-neighbor lookup, and say what the softmax temperature controls. (ii) Compare one self-attention layer with one RNN layer for a length-$L$ sequence, in terms of the longest path a gradient travels between two positions and the amount of work that can be parallelized.
---
 
## Part II: Post-training a Pretrained Model [65 marks]
 
A pre-trained base model predicts the next token well but does not follow instructions. You will post-train a real open-source base model into an instruction follower and measure what changed. Use a small base model that fits a T4, e.g. Qwen2.5-0.5B or GPT-2; a stronger instruct model is used only as an automatic judge.
 
1. **The base model, zero-shot (10 points).** Load the base model and prompt it with 10 instructions (e.g. from a held-out slice of `tatsu-lab/alpaca`). Show, with two or three transcripts, that it continues text rather than following the instruction, and define the evaluation you will reuse in part 3 (Evaluation): a pairwise win-rate judged by an instruct model, plus one objective check such as output-format adherence.
2. **Supervised fine-tuning with LoRA (25 points).** Fine-tune the base model with LoRA (PEFT/TRL `SFTTrainer`) on a few-thousand-example instruction set (e.g. 3–5k Alpaca or Dolly examples) using the model's chat template. Report your LoRA configuration ($r$, $\alpha$, target modules, dropout), hyperparameters, and the training-loss curve. State the number of trainable vs. total parameters and explain why LoRA makes this feasible on a T4. Finally, show that the same prompts from part 1 now produce instruction-following answers.
3. **Evaluation (20 points).** On a held-out set of ≥ 25 instructions, compare base vs. SFT: (a) the win-rate of SFT over base, judged by an instruct model (e.g. Llama-3-8B-Instruct, 4-bit) with the prompt asking for `[[A]]`/`[[B]]`/`[[C]]` (count a tie as half a win); (b) a positional-bias check — swap the two answers and report the consistency rate (the fraction of items on which the judge prefers the same answer regardless of order); (c) your objective format check from part 1. Report all three numbers and read them in two or three sentences.
4. **Analyze the alignment cost (10 points).** Evaluate base and SFT on a small capability probe (e.g. 50 items of a multiple-choice or arithmetic set, scored by exact match). Did instruction-tuning help, hurt, or leave raw capability unchanged? Relate your finding to catastrophic forgetting and to why LoRA (which freezes the base weights) can mitigate it.
 
