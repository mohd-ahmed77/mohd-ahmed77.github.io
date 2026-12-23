---
layout: about
title: about
permalink: /
subtitle: B.Tech Computer Science and Engineering, <a href='https://jamiahamdard.edu/'>Jamia Hamdard</a>, New Delhi · Trustworthy AI

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Jamia Hamdard (Deemed to be University)</p>
    <p>New Delhi, India</p>
    <p><a href="mailto:mohdahmed752390@gmail.com">mohdahmed752390@gmail.com</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # profile links are shown under the introduction instead (_includes/profiles.liquid)

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 8 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I am a final-year B.Tech Computer Science student at Jamia Hamdard, New Delhi, working on **trustworthy AI**: how bias, hallucination and unreliable explanations arise in modern models, and how to measure them properly.

I am a co-author of **three accepted papers**, including one at the [Muslims in ML workshop at **NeurIPS 2026**](https://openreview.net/forum?id=cDYak3Ljag), covering large language models, vision-language models and medical imaging. My hands-on work in these papers has been building controlled datasets, fine-tuning and training models (QLoRA on Qwen2.5, InceptionV3 with CBAM), and extracting internal representations from vision-language models.

The project that pulled me into research was one where our idea did not work: adding an attention module to a brain-tumor classifier improved accuracy in one random seed and lowered it in three. Since then, the question I care about is not only how well a model scores, but **whether its answer rests on the right evidence**.

{% include profiles.liquid %}

**Research interests:** vision-language models (VLMs) and their hallucinations, AI agents, Vision Transformers and hybrid CNN–Transformer models, and computer vision for medical imaging.

- **Hallucination in vision-language models**: using a model's own hidden states to detect claims the image does not support.
- **Agentic AI**: how tool-using and multi-agent systems can check each action against independent evidence before acting.
- **Vision Transformers and hybrid CNN–Transformer models**: what attention adds over convolution, and when it really helps.
- **Computer vision for medical imaging**: reliable classifiers whose explanations point to the right evidence.
- **Bias and safety in LLMs**: which harmful associations post-training removes, and which it only hides.

I also like to build the systems I study, from [Zoro](https://ethglobal.com/showcase/zoro-eg0dr), a firewall between AI agents and MCP tools, to [Yuki](https://yuki.caspx.in/), a clearing house for swarms of AI agents.

I am seeking a **fully funded, research-based MS or PhD in Artificial Intelligence**, starting after I graduate in 2027, to study why these failures occur inside models and how training can prevent them.

<h2>education</h2>

{% include education.liquid %}
