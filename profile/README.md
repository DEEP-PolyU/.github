<a href="https://www4.comp.polyu.edu.hk/~xiaohuang/people.html">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lab-dark.png">
    <img src="./assets/lab.png" width="100%" alt="PolyU X AI Lab · Department of Computing, The Hong Kong Polytechnic University">
  </picture>
</a>

<p align="center">
  <a href="https://www4.comp.polyu.edu.hk/~xiaohuang/people.html"><strong>People</strong></a> ·
  <a href="https://www4.comp.polyu.edu.hk/~xiaohuang/research.html"><strong>Research</strong></a> ·
  <a href="https://www4.comp.polyu.edu.hk/~xiaohuang/publications.html"><strong>Publications</strong></a> ·
  <a href="https://www4.comp.polyu.edu.hk/~xiaohuang/people.html#open-positions"><strong>Join&nbsp;us</strong></a>
</p>

Led by [Xiao Huang](https://www4.comp.polyu.edu.hk/~xiaohuang/), we study how AI uses graphs to connect evidence across conversations, documents, and databases.

## Research highlights

<table>
  <tr>
    <td align="center" width="17%"><img src="./assets/memory.svg" width="124" alt=""></td>
    <td>
      <strong>AI agents and memory</strong><br>
      How can an agent recall a decision made weeks ago? <a href="https://github.com/Zero-Mem/Zero-mem"><strong>Zero-Mem</strong></a> searches conversations by entity and time. It calls a language model only to write the answer.<br>
      <a href="https://arxiv.org/abs/2607.29377">Paper</a> &nbsp;·&nbsp; <a href="https://github.com/DEEP-PolyU/Awesome-GraphMemory">Awesome-GraphMemory</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="17%"><img src="./assets/retrieval.svg" width="124" alt=""></td>
    <td>
      <strong>Graph RAG</strong><br>
      What if the answer spans several documents? <a href="https://github.com/DEEP-PolyU/LinearRAG"><strong>LinearRAG</strong></a> links entities, sentences, and passages to retrieve the evidence. <a href="https://github.com/DEEP-PolyU/MoG"><strong>MoG</strong></a> selects specialized graphs for each question.<br>
      <a href="https://proceedings.iclr.cc/paper_files/paper/2026/file/ee1955739b91db042e659b6f782a5e79-Paper-Conference.pdf">ICLR 2026</a> &nbsp;·&nbsp; <a href="https://deep-polyu.github.io/RAG/">Benchmarks</a> &nbsp;·&nbsp; <a href="https://github.com/DEEP-PolyU/Awesome-GraphRAG">Awesome-GraphRAG</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="17%"><img src="./assets/sql.svg" width="124" alt=""></td>
    <td>
      <strong>Text-to-SQL</strong><br>
      A query runs. Does it answer the right question? <a href="https://github.com/DEEP-PolyU/KaSLA"><strong>KaSLA</strong></a> selects the tables and columns a question needs. <a href="https://github.com/DEEP-PolyU/ErrorLLM"><strong>ErrorLLM</strong></a> corrects errors in the generated SQL.<br>
      <a href="https://arxiv.org/abs/2502.12911">ICDE 2026</a> &nbsp;·&nbsp; <a href="https://arxiv.org/abs/2603.03742">KDD 2026</a> &nbsp;·&nbsp; <a href="https://github.com/DEEP-PolyU/Awesome-LLM-based-Text2SQL">Awesome-LLM-based-Text2SQL</a>
    </td>
  </tr>
</table>

## Knowledge Graphs

See [Error-Aware and Contrastive Knowledge Graph Learning](https://www4.comp.polyu.edu.hk/~xiaohuang/knowledge-graph-learning.html#methods) for tutorials and datasets. Each ZIP contains the Python 3.14 project edition.

| Project | What it does | Code |
| --- | --- | :---: |
| [**AEKE**](https://github.com/DEEP-PolyU/AEKE) | Ranks doubtful facts and predicts missing entities using optional entity attributes. | [ZIP](https://github.com/DEEP-PolyU/AEKE/releases/download/project-v1/AEKE.zip "Download AEKE.zip") |
| [**NORAN**](https://github.com/DEEP-PolyU/NORAN) | Predicts relations between entities, including those unseen during training. | [ZIP](https://github.com/DEEP-PolyU/NORAN/releases/download/project-v1/NORAN.zip "Download NORAN.zip") |
| [**HamQA**](https://github.com/DEEP-PolyU/HamQA_TheWebConf23) | Combines text and multi-hop graph paths to answer multiple-choice questions. | [ZIP](https://github.com/DEEP-PolyU/HamQA_TheWebConf23/releases/download/project-v1/HamQA.zip "Download HamQA.zip") |
| [**KnowGPT**](https://github.com/DEEP-PolyU/KnowGPT) | Selects graph evidence and prompt formats for language models. | [ZIP](https://github.com/DEEP-PolyU/KnowGPT/releases/download/project-v1/KnowGPT.zip "Download KnowGPT.zip") |
| [**KAEL**](https://github.com/DEEP-PolyU/KAEL_WSDM23) | Combines detector rankings to prioritize facts for expert review. | [ZIP](https://github.com/DEEP-PolyU/KAEL_WSDM23/releases/download/project-v1/KAEL.zip "Download KAEL.zip") |
| [**CAGED**](https://github.com/DEEP-PolyU/CAGED_CIKM22) | Uses contrastive learning to flag potentially incorrect triples. | [ZIP](https://github.com/DEEP-PolyU/CAGED_CIKM22/releases/download/project-v1/CAGED.zip "Download CAGED.zip") |

## Graph learning and applications

- **Recommender systems.** [GDL4LLM](https://huachzhou.github.io/graph_language.github.io/) treats paths through a graph as sentences. We apply this idea to [user–item graphs](https://www4.comp.polyu.edu.hk/~xiaohuang/publications.html#p023) to predict what people might like.
- **AI for education.** [Slides2MindMap](https://github.com/YZWANG02/Slides2MindMap) turns slides into concept maps. [K-Cube](https://www4.comp.polyu.edu.hk/~xiaohuang/research.html#education) connects courses through prerequisites.
- **Mathematical reasoning.** [RV-Bench](https://github.com/DEEP-PolyU/RV-Bench) tests whether models can solve familiar problems with new numbers.

<details>
<summary><strong>Earlier work on knowledge graphs and network embeddings</strong></summary>

- **Question answering and graph refinement** &nbsp; [KEQA](https://github.com/DEEP-PolyU/KEQA_WSDM19) · [LLM4EA](https://github.com/chensyCN/llm4ea_official)
- **Attributed networks** &nbsp; [AANE](https://github.com/DEEP-PolyU/AANE_Python) (includes BlogCatalog and Flickr) · [FeatWalk](https://github.com/DEEP-PolyU/FeatWalk_AAAI19) · [GraphRNA](https://github.com/DEEP-PolyU/GraphRNA_KDD19)

</details>

---

**Join the lab** &nbsp; We welcome applications for PhD and postdoctoral positions. [How to apply →](https://www4.comp.polyu.edu.hk/~xiaohuang/people.html#open-positions)
