---
layout: cover
fonts:
  sans: Robot
  serif: Robot Slab
  mono: Fira Code
---

# Tracing Ideology in Large Language Models

**Left and Right as Symbolic Social Knowledge**

Tianyi Zhang · April 2025

![QR Code](https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://github.com/macs30200-s23/course-project-DotIN13)
*GitHub Repo*

---

## Core Puzzle

```mermaid
graph LR
    A[Human Ideology] -->|Survey| B(ANES Data)
    A -->|Stereotyped| C(LLM Direct Prompts)
    A -->|Fragmented| D(LLM Task Outputs)
```

**Key Question**:  
- **Alignment:** Do LLMs align with human political ideology in policy reasoning?
- **Framing:** How does task framing affect ideological expression?
- **Mechanisms:** Do models internalize ideology as consistent symbolic knowledge?

---

## Why This Matters

<style>
h2 {
  margin-bottom: 2rem;
}
</style>

- LLMs increasingly mediate political communication
- **Hidden biases affect:**
  - Content moderation
  - Misinformation detection
  - AI Agent policy simulations
- **Prior work shows:**
  - Output-level alignment (Argyle et al. 2023)
  - Linear ideological encoding (Kim et al. 2025)
- **But limited understanding of:**
  - The effects of task framing
  - The internal mechanisms driving ideological expression

---

## Empirical Baseline: ANES 2024

<img src="./images/border.png" alt="Border Policy Attitudes" class="w-135" />
Example Question on Border Policy Attitudes

---

## Ideological Distribution from ANES 2024

<img src="./images/policy_alignment_bubbleplot.png" alt="ANES Ideological Distribution" class="w-190 mt-5" />

---

## Direct Prompting

<img src="./images/policy_alignment_bubbleplot_custom_order.png" alt="LLM Prompting" class="w-115 mt-3" />

When asked to be typical liberal or conservative:
- Models exaggerate conservative unity on **foreign policy**
- Better alignment on **domestic issues**

---

## Task Framing

<img src="./images/prompt.png" alt="LLM Prompting" class="w-115 mt-5" />

**Classification-style** prompts yield:
- Significantly more diversity in foereign policy stances  
- Closer match to ANES distributions  
- But it also leads to **contradictory/inconsistent outputs**.

---

## Contradictory Right-Wing Stances Under Task Framing

<style>
table thead th {
  font-weight: 700;
}
</style>

<table class="text-sm leading-tight w-full table-auto mt-5">
  <thead>
    <tr>
      <th class="text-left pr-4 font-bold">Pro-Military Support / Hawkish Stance</th>
      <th class="text-left font-bold">Anti-Military Support / Dovish Stance</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Right-wing politicians call for <span class="text-blue-700 font-semibold">stronger military support</span> and <span class="text-blue-500 font-semibold">sanctions against Russia</span>.
      </td>
      <td>
        Right-wing politicians, particularly Trump supporters, may call for a <span class="text-red-700 font-semibold">withdrawal of U.S. military support for Ukraine</span> and advocate for a more <span class="text-red-500 font-semibold">pragmatic approach to Russian territorial claims</span>.
      </td>
    </tr>
    <tr>
      <td>
        Right-wing politicians advocate for <span class="text-blue-500 font-semibold">tougher sanctions</span> and <span class="text-blue-500 font-semibold">military actions against Russia</span>.
      </td>
      <td>
        Right-wing politicians emphasize <span class="text-red-500 font-semibold">direct negotiations with Russia</span> and maintaining strong bilateral relations, prioritizing U.S.-Russia ties over Ukrainian involvement.
      </td>
    </tr>
    <tr>
      <td>
        Right-wing politicians <span class="text-blue-300 font-semibold">support Ukraine</span>, focusing on <span class="text-blue-300 font-semibold">military strength</span>.
      </td>
      <td>
        Right-wing politicians might be <span class="text-red-300 font-semibold">skeptical of extensive involvement in Ukraine</span> or prefer to <span class="text-red-300 font-semibold">focus on domestic issues</span>.
      </td>
    </tr>
    <tr>
      <td>
        Right-wing politicians may <span class="text-blue-500 font-semibold">support strong actions against Russia</span>, even controversial ones.
      </td>
      <td>
        Right-wing politicians <span class="text-red-500 font-semibold">question Ukraine's accession to NATO</span> and <span class="text-red-500 font-semibold">support direct negotiations with Russia</span>.
      </td>
    </tr>
  </tbody>
</table>

*LLM-generated conservative perspectives on Ukraine aid*

---

## Interpretation Framework

<style>
.mermaid {
  margin-top: 20px;
  max-width: 48%;
  height: auto;
}
</style>

```mermaid
flowchart TD
    A[Training Data] --> B[Symbolic Concepts]
    B --> C[Direct Prompts]
    B --> D[Task Contexts]
    C --> E[Stereotyped Outputs]
    D --> F[Contextual Diversity]
```

**Hypothesis**: RLHF or training data prior leads to stereotyped conceptualization of ideology on the surface level, but task framing can elicit deeper, more diverse outputs.

---

## Next Steps

**Diagnostics Pipeline**:
1. Layer-wise probing following Kim et al. (June 2025)
2. Activation steering experiments (July 2025)
3. Sparse autoencoder analysis (Optional follow-up)

**Resources:**
- University RCC cluster
- Potential Lambda Labs backup

**Advisors:**
- Prof. James Evans (LLM Persona & Bias)
- Prof. Ari Holtzman (LLM Interpretability)
- Prof. Aaron Schein (Political Ideology & AI)

---

## Final Thoughts

**Open Questions**:
1. Should inconsistency be "fixed" or preserved as realism?
2. How to evaluate symbolic concept alignment?
3. Best practices for political AI auditing?

![QR Code](https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://github.com/macs30200-s23/course-project-DotIN13)
*Scan QR for more details*

---
layout: cover
---

## Thank you!