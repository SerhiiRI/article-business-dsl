<div align="center">
  <h1>Bridging the Semantic Gap</h1>
  <p><strong>Serhii Riznychuk</strong></p>
  <p>2026</p>
</div>

<br>

## About This Series

This repository contains a series of articles dedicated to a chronic pain point in modern software engineering: the **Semantic Gap** between business requirements and codebase reality. 

For years, the industry has tried to patch this gap with process methodologies (Scrum, Agile) and drawing conventions (UML). But these tools only optimize *how* we describe tasks, not the shared vocabulary we use to understand them. As a result, code inevitably degrades under business pressure, and God-functions become the norm.

These articles explore why both the OOP establishment and the "hacker anarchy" fail at this communication layer, and propose a pragmatic architectural solution: **Business-Data-DSL**. It is a language-neutral format that describes business logic using Directed Acyclic Graphs (DAGs) in JSON. No theoretical fluff, no new programming languages to learn—just a practical approach to building a shared, executable contract between managers and engineers.

## Table of Contents

The original articles are written in Ukrainian and formatted as `.org` files for native GitHub rendering. 

* 📁 **[ukrainian/](./ukrainian/)**
  * [Part 1. The Problem. Why Business and Engineering Speak Different Languages](./ukrainian/01_philosophy.org)
  * [Part 2. The Solution. A Custom Language in Business Reality](./ukrainian/02_solution.org)
  * [Part 3. Commando. An Executable Format](./ukrainian/03_commando.org)
  * [Part 4. Patterns. When the Format Becomes a Machine](./ukrainian/04_patterns.org)

## Internationalization (i18n)

Currently, the text is available in Ukrainian. I plan to translate the series into English and Polish, which will be added to respective directories (`english/`, `polish/`) in the future.

## The `commando` Library

The practical implementation of the graph executor discussed in Parts 3 and 4 is not just a concept. It is a working open-source Clojure library. You can find the engine here:

🔗 **[funkcjonariusze/commando](https://github.com/funkcjonariusze/commando)**

## License

This repository uses dual licensing to protect the text while keeping the technical solutions open:

* **Article Text:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material as long as appropriate credit is given.
* **Code Snippets & JSON Examples:** Licensed under the [MIT License](https://opensource.org/license/mit). Feel free to use them in your own projects.
* **Commando Library:** Distributed under the [Eclipse Public License 2.0](https://www.eclipse.org/legal/epl-2.0/).
