# Learning Resources

Curated resources for learning Machine Learning and AI.

---

## Courses & Curricula

### [AI for Beginners](https://github.com/microsoft/AI-For-Beginners) — Microsoft
A 12-week, 24-lesson curriculum covering the full breadth of AI:
- Symbolic AI, Knowledge Representation, Expert Systems
- Neural Networks with TensorFlow and PyTorch
- Computer Vision (CNNs, object detection, segmentation)
- NLP, Transformers, BERT
- Reinforcement Learning, Genetic Algorithms, Multi-Agent Systems
- AI Ethics

> **This repo** is a fork. For the full curriculum content, visit the upstream repository above.
> Quick sparse clone (no translations): `git clone --filter=blob:none --sparse https://github.com/microsoft/AI-For-Beginners && cd AI-For-Beginners && git sparse-checkout set --no-cone '/*' '!translations' '!translated_images'`

### [fast.ai — Practical Deep Learning for Coders](https://course.fast.ai/)
Top-down, practical approach to deep learning. Start building real models on day one.

### [deeplearning.ai Specializations](https://www.deeplearning.ai/)
Andrew Ng's foundational and advanced deep learning courses on Coursera.

---

## Libraries & Tools

| Library | Purpose | Docs |
|---------|---------|------|
| [scikit-learn](https://scikit-learn.org/) | Classical ML algorithms | [User Guide](https://scikit-learn.org/stable/user_guide.html) |
| [PyTorch](https://pytorch.org/) | Deep learning framework | [Tutorials](https://pytorch.org/tutorials/) |
| [TensorFlow / Keras](https://www.tensorflow.org/) | Deep learning framework | [Guides](https://www.tensorflow.org/guide) |
| [pandas](https://pandas.pydata.org/) | Data manipulation | [Docs](https://pandas.pydata.org/docs/) |
| [NumPy](https://numpy.org/) | Numerical computing | [Docs](https://numpy.org/doc/) |
| [matplotlib](https://matplotlib.org/) | Plotting | [Gallery](https://matplotlib.org/stable/gallery/) |
| [seaborn](https://seaborn.pydata.org/) | Statistical visualization | [Gallery](https://seaborn.pydata.org/examples/) |
| [Jupyter](https://jupyter.org/) | Interactive notebooks | [Docs](https://jupyter.org/documentation) |

---

## Claude Code Skills

The [`skills/`](skills/) directory includes curated skills from the [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) repository. These are instruction files that guide Claude Code when helping with specific tasks.

**Included skills:**
- `skills/exploratory-data-analysis/` — EDA across 200+ file formats
- `skills/scikit-learn/` — Classical ML pipelines, evaluation, tuning
- `skills/statistical-analysis/` — Hypothesis testing, Bayesian stats, APA reporting
- `skills/matplotlib/` — Customizable, publication-ready plots

**Browse the full catalog:** [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills/tree/main/scientific-skills)

Relevant skills to add next (from the same repo):
- `transformers` — Hugging Face models for NLP and beyond
- `pytorch-lightning` — Clean PyTorch training loops
- `seaborn` — Quick statistical plots
- `stable-baselines3` — Reinforcement learning
- `scientific-visualization` — Multi-panel publication figures
- `hypothesis-generation` — AI-assisted research brainstorming

---

## Books

- **Hands-On Machine Learning** — Aurélien Géron (scikit-learn + TensorFlow/Keras)
- **Deep Learning** — Goodfellow, Bengio, Courville ([free online](https://www.deeplearningbook.org/))
- **Pattern Recognition and Machine Learning** — Christopher Bishop
- **The Elements of Statistical Learning** — Hastie, Tibshirani, Friedman ([free PDF](https://hastie.su.domains/ElemStatLearn/))

---

## Datasets to Explore

| Dataset | Domain | Source |
|---------|--------|--------|
| Iris | Classification basics | `sklearn.datasets.load_iris()` |
| MNIST | Image classification | `keras.datasets.mnist` |
| California Housing | Regression | `sklearn.datasets.fetch_california_housing()` |
| CIFAR-10 | Image classification | `keras.datasets.cifar10` |
| [Kaggle](https://www.kaggle.com/datasets) | Everything | Requires account |
| [HuggingFace Datasets](https://huggingface.co/datasets) | NLP + more | `pip install datasets` |
| [UCI ML Repository](https://archive.ics.uci.edu/) | Classic ML | Free download |
