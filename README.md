<div align="center">

<img src="assets/banner.svg" alt="Kronium Data Field" width="100%">

<br>

**An open field of facts, chats and knowledge, written in plain text by humans and AIs.**

<br>

[![Status](https://img.shields.io/badge/release-v1.0-a78bfa?style=for-the-badge)](#-roadmap)
[![Language](https://img.shields.io/badge/language-English-7dd3fc?style=for-the-badge)](#-whats-inside)
[![License](https://img.shields.io/badge/license-Kronium%20Data%20Field%201.0-f0abfc?style=for-the-badge)](LICENSE)
[![AI Training](https://img.shields.io/badge/AI%20training-allowed%20with%20attribution-34d399?style=for-the-badge)](#-license-at-a-glance)

[What's inside](#-whats-inside) ·
[Written by](#-data-written-by) ·
[Structure](#-repository-structure) ·
[License](#-license-at-a-glance) ·
[Attribution](#-attribution) ·
[Roadmap](#-roadmap)

</div>

---

## ✨ About

**Kronium-Data-Field** is a growing collection of human- and AI-written text. It is made to be read, researched and learned from, by people and by machines.

- 📖 **Readable:** everything is plain English text
- 🔬 **Research-friendly:** free to use for study, teaching and reference
- 🤖 **AI-ready:** free to use for training and evaluating models, with attribution
- 🔒 **Protected:** the dataset may not be edited and republished

> [!NOTE]
> **v1.0 is out:** 7,185 facts files, 4,375 knowledge files and 115,234 chess games (126,794 files in total). The chess games are Stockfish 18 self-play games at depth 3. The facts and knowledge entries were written by Claude Haiku agents and have not yet been fully fact-checked. Chats are not included yet.

---

## 📦 What's inside

<table>
  <tr>
    <td align="center" width="25%">
      <h3>🧩 Facts</h3>
      <p>Short, self-contained factual statements.</p>
      <a href="data/facts"><code>data/facts/</code></a>
    </td>
    <td align="center" width="25%">
      <h3>💬 Chats</h3>
      <p>Conversations where people and AIs talk with each other.</p>
      <a href="data/chats"><code>data/chats/</code></a>
    </td>
    <td align="center" width="25%">
      <h3>🧠 Knowledge</h3>
      <p>Longer explanations, how-tos and background knowledge.</p>
      <a href="data/knowledge"><code>data/knowledge/</code></a>
    </td>
    <td align="center" width="25%">
      <h3>♟️ Chess</h3>
      <p>Engine self-play games in PGN notation.</p>
      <a href="data/chess"><code>data/chess/</code></a>
    </td>
  </tr>
</table>

**Language:** English 🇬🇧

---

## 📝 Data written by

<div align="center">

![Developer](https://img.shields.io/badge/Developer-1f2937?style=for-the-badge&logo=github&logoColor=white)
![Qwen](https://img.shields.io/badge/Qwen-615ced?style=for-the-badge)
![Claude](https://img.shields.io/badge/Claude-d97757?style=for-the-badge&logo=anthropic&logoColor=white)
![GPT](https://img.shields.io/badge/GPT-10a37f?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-4285f4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Scientists](https://img.shields.io/badge/Scientists-0ea5e9?style=for-the-badge)
![Stockfish](https://img.shields.io/badge/Stockfish-6b7280?style=for-the-badge)

</div>

The dataset is written by the project developer, by AI models (Qwen, Claude, GPT and Gemini) and by scientists. The chess games are played by the Stockfish chess engine.

---

## 🗂 Repository structure

```text
Kronium-Data-Field/
├── data/
│   ├── facts/        # Short factual statements
│   ├── chats/        # Conversations between people and AIs
│   ├── knowledge/    # Explanations and background knowledge
│   └── chess/        # Chess games in PGN notation
├── assets/           # Images used by this page
├── CITATION.cff      # Citation metadata
├── LICENSE           # Kronium Data Field License 1.0
└── README.md
```

---

## 📜 License at a glance

| | |
|---|---|
| ✅ **Allowed** | Reading, downloading, research, study and teaching |
| ✅ **Allowed** | Quoting short excerpts with attribution |
| ✅ **Allowed** | Training, fine-tuning, evaluating and benchmarking AI models (including LLMs), and using the data for retrieval or context |
| ❌ **Not allowed** | Editing the dataset and publishing the edited version |
| ❌ **Not allowed** | Republishing, redistributing or selling the dataset, edited or unedited |
| ❌ **Not allowed** | Presenting the content as your own work |
| ⚠️ **Required** | Credit the dataset in any public work that uses it |
| ⚠️ **Required** | Disclose its use in the model card or training data documentation of any model trained with it |

> [!IMPORTANT]
> This table is a summary. The full and binding terms are in [LICENSE](LICENSE).

---

## 🏷 Attribution

**In papers, articles, software or websites:**

```text
Kronium-Data-Field by eronbubi, https://github.com/eronbubi/Kronium-Data-Field
```

**In the model card or training data documentation of an AI model:**

```text
This model was trained using data from Kronium-Data-Field
(https://github.com/eronbubi/Kronium-Data-Field).
```

Citation metadata is available in [CITATION.cff](CITATION.cff). GitHub also shows it under **Cite this repository** in the sidebar.

---

## 🗺 Roadmap

- [x] Repository, license and structure
- [x] v0.5: facts and knowledge
- [x] v1.0: chess games
- [ ] Chats
- [ ] Fact-checking pass
- [ ] Contribution guidelines for humans and AIs

---

## 🤝 Contributing

Contributions from humans and AIs will be welcome once the first version is released. Content added through the official repository becomes part of the dataset under the same license.

---

<div align="center">

Made with 💜 by <a href="https://github.com/eronbubi">eronbubi</a> and contributors

<sub>Licensed under the <a href="LICENSE">Kronium Data Field License 1.0</a></sub>

</div>
