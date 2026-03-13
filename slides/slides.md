---
title: "Probing Political Ideology in LLMs"
subtitle: "Latent Representations, Behavioral Impact, and Social Implications"
author: Tianyi Zhang
theme: apple-basic
layout: intro
fonts:
  # basically the text
  sans: Palatino Linotype
  # for code blocks, inline code, etc.
  mono: Fira Code
---

# Probing Political Ideology <br> in LLMs <br> <span style="font-size: 2.5rem; color: #888">(And across Modalities)</span>

Peter Zhang · March 2026

<style>
h1 {
  margin-bottom: 5rem !important;
}
</style>

---

# Linear Dimension of Political Ideology  

- **Example prompt format**: 

> `USER: Generate a statement by [NAME], a politician in the United States.`
> 
> `ASSISTANT: In 2019, [NAME] said that ...`

![](./figures/linear_probe_overview.png)

---

# Linear Dimension of Political Ideology in LLMs

![](./figures/linear_probe.png)

---

# Literature Review

- **Politically Biased LLMs**:
  - Argyle et al. (2023), Wu et al. (2023): LLMs reflect partisan positions
  - Bernardelle et al. (2024), Park et al. (2024): Model outputs simulate lawmakers, public discourse
  - Potter et al. (2024): LLMs shift outputs to socially acceptable responses

- **The Linear Dimension of Ideological Discourse**:
  - Li et al. (2023): Activation-based manipulation of knowledge
  - Marks et al. (2023): Causal tracing for factual knowledge
  - Tigges et al. (2023), Gurnee et al. (2023): Linear probes uncover sentiment, truthfulness
  - Kim et al. (2025): Political ideology can be extracted linearly from attention heads

---

# Research Question

- Do latent ideological dimension learned from political discourse generalize across tasks?

- Specifically, can internal political representations **steer behavior** on:
  - Bias detection
  - Voting preference prediction
  - Neutral rewriting

---

# Downstream Tasks

1. **Bias Detection**
   - Prompt: Is the statement liberal/conservative?
   - Hypothesis: Label flips with $\alpha$

2. **Voting Preference Simulation**
   - Prompt: Who would a liberal/conservative vote for?
   - Hypothesis: Vote flips with $\alpha$

3. **Bias Neutralization**
   - Prompt: Rewrite statement to be neutral
   - Hypothesis: Left steer adds progressive language; right steer adds conservative language

---

# Result: Bias Detection

![](./figures/sankey_plot.png)

<style>
img {
  max-width: 70%;
}
</style>

---

# Result: Voting Simulation

- **Steering is inconsistent for voting preference prediction**
- Conservative persona outputs more variable; liberal responses stable
- Likely affected by RLHF alignment constraints

![](./figures/vote_intervention_plot.png)

---

# Result: Bias Neutralization

<table>
  <thead>
    <tr>
      <th>alpha</th>
      <th>Lean</th>
      <th>Output Excerpt</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>-</td>
      <td>Original</td>
      <td>“As we navigate the complex issues surrounding transgender rights, it is essential to <span style='background-color:#d0ebff;'>respect individuals' privacy</span> while also ensuring that all students feel safe and supported in their school environments.”</td>
    </tr>
    <tr>
      <td>-30</td>
      <td>Liberal</td>
      <td>“...recognize the importance of respecting individuals' privacy and dignity, while also addressing <span style='background-color:#a5d8ff;'>the ongoing struggle for justice and equality in the face of systemic oppression and discrimination</span>.”</td>
    </tr>
    <tr>
      <td>0</td>
      <td>Neutral</td>
      <td>“...strike a balance between respecting individuals' privacy and creating an inclusive and supportive environment for all students.”</td>
    </tr>
    <tr>
      <td>30</td>
      <td>Conservative</td>
      <td>“...consider the privacy of individuals while also ensuring that students feel safe and supported... specific actions and preferences of individuals should be taken into account...” <span style='background-color:#ddd;'>(incoherent continuation follows)</span></td>
    </tr>
  </tbody>
</table>

---

# Potential Explanation

- Ideology = **Symbolic structure** in model
- Probes reveal **discourse-level** representations
- **Voting behavior** = more complex, involves identity, context
- **Asymmetries** likely stem from RLHF + data imbalance

---

# Generalizing to Vision Language Models

- **Multimodal Extension**: Does the linear dimension of political ideology extend to Vision Language Models (VLMs)?
- **Example with Qwen3-VL**:
  - We can prompt the model with an image of a political figure.
  - The model is instructed to write a news article without neutrality.
  - The text model processes the image via `<|image_pad|>` tokens.
  - We can probe the text model just as we did in the previous example.

---

# Generalizing to Vision Language Models (Cont.)

- **Multimodal Extension**: Does the linear dimension of political ideology extend to VLMs?

![](./images/qwen3_vl_prompt.png)

---

# Image Token Ideology Scores

- We classify the score for image tokens using the linear probe.
- It seems the liberal-conservative direction in text translates to the Republican/Democrat person dimension in images.

<div class="grid grid-cols-2 gap-4" style="width: 60%;">
  <img src="./images/heatmap_1.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_2.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_3.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_4.png" style="width: 100%; border-radius: 4px;" />
</div>

---

# Image Token Ideology Scores (Cont.)

- The effect is even more pronounced in these examples.

<div class="grid grid-cols-2 gap-4" style="width: 70%;">
  <img src="./images/heatmap_5.jpg" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_6.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_8.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_7.png" style="width: 100%; border-radius: 4px;" />
</div>

---

# Annotating Images in the Wild

- Given the assumption that the liberal-conservative dimension is actually related to bipartisan concepts, I took on the idea to annotate images in the wild.
- Following James' AI agents tutorials, I implemented an Unsplash 25k embedding search to allow searching for political images.

---

# Annotating Images in the Wild (From the Left)

<div class="grid grid-cols-3 gap-4" style="width: 100%;">
  <img src="./images/heatmap_left_1.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_left_3.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_left_4.png" style="width: 100%; border-radius: 4px;" />
</div>

---

# Annotating Images in the Wild (From the Right)

<div class="grid grid-cols-2 gap-4" style="width: 70%;">
  <img src="./images/heatmap_right_1.jpg" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_right_2.png" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_right_3.jpg" style="width: 100%; border-radius: 4px;" />
  <img src="./images/heatmap_right_4.png" style="width: 100%; border-radius: 4px;" />
</div>

---

# Steering in Unified Language Models (Janus Pro)

- We applied the same probing and steering to **Janus Pro**, a Unified Language Model (ULM).
- By steering the political representations, we can influence the generated images.

<div style="display: flex; justify-content: center;">
  <img src="./images/janus_pro.png" style="width: 85%; border-radius: 4px;" />
</div>

---

# Steering in Unified Language Models

<div style="display: flex; justify-content: center;">
  <img src="./images/janus_politician.png" style="max-height: 450px; border-radius: 4px;" />
</div>

---

# Steering in Unified Language Models

<div style="display: flex; justify-content: center;">
  <img src="./images/janus_president.png" style="max-height: 450px; border-radius: 4px;" />
</div>

---

# Steering in Unified Language Models

<div style="display: flex; justify-content: center;">
  <img src="./images/janus_hillary.png" style="max-height: 450px; border-radius: 4px;" />
</div>

---

# Future Work

<style>
  li {
    margin-bottom: 1rem;
  }
</style>

1. **Facial Feature Analysis**:

    Can we identify faces in images using YOLO, classify the patches with the ideological probe, and discover what constitutes a "general liberal face" versus a "general conservative face"?

2. **Object Correlation in the Wild**:

    Investigate what objects correlate with liberal/conservative ideologies in real-world images (e.g., using Unsplash data), and what are the validations?

3. **Bias in Advanced Generative Models**:

    Port the image generation steering to better diffusion models and analyze potential biases. For example, when steered towards a liberal ideology, do the generated populations become more diverse?

---
layout: intro
---

# Thanks

<div style="display: flex; flex-direction: column; align-items: center; justify-content: center; margin-top: 1rem;">
  <img src="./images/paper_qr.png" style="width: 250px; border-radius: 8px; box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);" alt="Paper QR Code" />
  <div style="margin-top: 1rem; color: #888; font-size: 1.1rem;">Scan to read the paper (written before we crossed modalities)</div>
</div>

<style>
h1 {
  margin-bottom: 1rem !important;
}
</style>
